# Documentación del proyecto

**Autor/a:** Lorena Abalde
**Opción:** Floci

## 1. Arquitectura

El proyecto despliega una red y unos servidores web con nginx en dos entornos, desarrollo (dev) y producción (pro), a partir del mismo código. Producción tiene alta disponibilidad (dos servidores en dos zonas) y un bucket para los logs; desarrollo es una versión mínima para simplificar y abaratar costes.

| | dev | pro |
| --- | --- | --- |
| Zonas | 1 (eu-west-1a) | 2 (eu-west-1a y eu-west-1b) |
| Servidores | 1 (a) | 2 (a y b, uno en cada zona) |
| Bucket de logs | No | Sí (`<prefijo>-pro-logs`), privado, cifrado y con caducidad de 30 días |
| Estado | S3: `dev/terraform.tfstate` | S3: `pro/terraform.tfstate` |
| Recursos | 9 | 20 |

Los dos estados se guardan en el mismo bucket (`<prefijo>-tfstate-proyecto`), creado por `bootstrap/`, con versionado, cifrado, sin acceso público y con bloqueo nativo de S3 (`use_lockfile = true`).

```
dev  · VPC 10.0.0.0/16 ── Subred 1a ── EC2 a (nginx · IMDSv2 · disco cifrado)

pro  · VPC 10.0.0.0/16 ─┬─ Subred 1a ── EC2 a (nginx · IMDSv2 · disco cifrado)
                        └─ Subred 1b ── EC2 b (nginx · IMDSv2 · disco cifrado)
       Bucket de logs (privado y cifrado)

Bucket del estado ── dev/terraform.tfstate
                  └─ pro/terraform.tfstate
```

## 2. Cómo se ha organizado el código

- **`bootstrap/`**: crea el bucket del estado. Su propio estado es local, porque el bucket no puede guardar el estado de quien lo crea.
- **`modules/`**: tres módulos reutilizables que usan los dos entornos:
  - `red`: VPC, una subred pública por zona, Internet Gateway y tabla de rutas.
  - `servidor_web`: grupo de seguridad, sus reglas e instancia EC2 con nginx.
  - `logs`: bucket S3 para logs, con versionado, caducidad, cifrado y bloqueo de acceso público.
- **`envs/dev` y `envs/pro`**: un directorio por entorno, cada uno con su backend (`key` distinta en S3). La configuración de cada entorno (zonas y servidores) está en `locals` dentro de su `main.tf`, sin `.tfvars` de entorno. Los `terraform.tfvars` solo guardan los datos personales (prefijo, uso de Floci y AMI) y no se suben a Git.

Bucles utilizados:
- `count` en `modules/red`: una subred y una asociación de rutas por cada zona, con `cidrsubnet()` para calcular el rango de cada subred.
- `for_each` sobre `local.servidores` en los entornos: un módulo `servidor_web` por servidor (`module.web["a"]`, `module.web["b"]`). Al identificarse por clave, añadir o quitar un servidor no afecta a los demás.
- `for_each` en `servidor_web`: una regla de entrada por cada puerto.
- Expresión `for` en `local.subred_de` (reparte los servidores entre las subredes) y en el output `urls`.


## 3. Decisiones de seguridad

| Medida | Dónde | Por qué |
| --- | --- | --- |
| IMDSv2 obligatorio (`http_tokens = "required"`) | `modules/servidor_web` | Evita que se roben las credenciales de la instancia mediante ataques SSRF al servicio de metadatos (AWS-0028) |
| Disco raíz cifrado (`root_block_device { encrypted = true }`) | `modules/servidor_web` | Protege los datos en reposo (AWS-0131) |
| Cifrado SSE-S3 (AES256) | `modules/logs`, `bootstrap` | Los logs y el estado se guardan cifrados |
| Bloqueo de acceso público (los cuatro a `true`) | `modules/logs`, `bootstrap` | Ningún bucket puede hacerse público por error (AWS-0086, 0087, 0091, 0093) |
| Versionado | `bootstrap`, `modules/logs` | Permite recuperar versiones anteriores del estado y de los logs |
| Bloqueo del estado (`use_lockfile = true`) | backend S3 | Impide que dos personas apliquen cambios a la vez sobre el mismo estado |
| Sin credenciales en el repositorio | `.gitignore` | `terraform.tfvars`, `.tfstate` y `.terraform/` no se versionan |

### Hallazgos de Trivy aceptados

Cada excepción (`#trivy:ignore:...`) está justificada aquí y en un comentario junto al recurso.

| Regla | Severidad | Justificación |
| --- | --- | --- |
| AWS-0104 | CRITICAL | `modules/servidor_web`, regla de salida: el servidor necesita salir a Internet para instalar paquetes y actualizaciones.|
| AWS-0164 | HIGH | `modules/red`, subredes públicas: no hay balanceador, así que los servidores web tienen que ser accesibles directamente y las subredes asignan IP pública. |
| AWS-0132 | HIGH | `modules/logs` y `bootstrap`, recurso de cifrado: cifrado sin clave KMS propia. |

## 4. CI/CD

| Workflow | Cuándo se ejecuta | Qué hace |
| --- | --- | --- |
| `ci.yml` | En cada push y en cada pull request | Ejecuta `scripts/ci.sh`: `terraform fmt -check`, `terraform validate` en cada configuración, TFLint y Trivy (falla si hay hallazgos HIGH o CRITICAL). |
| `despliegue-prueba.yml` | En cada push a `main` o a mano | Arranca un Floci efímero en el propio runner y ejecuta `scripts/despliegue-prueba.sh`: crea el bucket del estado, despliega dev con el estado en S3, comprueba las instancias y el estado, y lo destruye todo al terminar (también si algo falla). |
| `despliegue-aws.yml` | — | No lo he usado. |

## 5. Cómo desplegar

```bash
# 0. Floci
docker run -d --name floci -p 4566:4566 -v /var/run/docker.sock:/var/run/docker.sock floci/floci:latest-compat

# 1. Bucket del estado (terraform.tfvars: prefijo y usar_floci = true)
cd bootstrap
cp ../envs/dev/terraform.tfvars.example terraform.tfvars
terraform init && terraform apply
terraform output bucket_estado

# 2. Cada entorno (terraform.tfvars: prefijo, usar_floci = true y ami_id)
cd ../envs/dev            # después, lo mismo en ../envs/pro
cp terraform.tfvars.example terraform.tfvars 
terraform init
terraform apply
```

**Destruir**, en orden inverso:

```bash
cd envs/pro  && terraform destroy
cd ../dev    && terraform destroy
cd ../../bootstrap && terraform destroy
```

## 6. Mejoras posibles

- **Balanceador y subredes privadas**: un ALB en las subredes públicas y los servidores en subredes privadas con NAT Gateway, para que dejen de ser públicos (resolvería AWS-0164 y permitiría restringir la salida, AWS-0104).
- **HTTPS**: certificado de ACM en el balanceador.
- **VPC Flow Logs** enviados al bucket de logs (AWS-0178) y **registro de acceso a S3** (AWS-0089).
- **Claves KMS propias** si hubiera requisitos de auditoría o rotación de claves (AWS-0132).
- **Despliegue en AWS desde el pipeline con OIDC** (`despliegue-aws.yml`), sin claves guardadas, y con aprobación manual para producción.
- **Fijar la versión de la imagen de Floci** en el workflow en lugar de `latest-compat`, para que el pipeline sea reproducible.
- **Versionar los módulos** (etiquetas de Git o un registry privado) para que cada entorno elija cuándo recibe los cambios.

