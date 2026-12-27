# Streaming desde AWS Lambda con Function URL

Una función Node.js envía tres líneas de texto, con una pausa entre las líneas, por una Function URL en modo `RESPONSE_STREAM`. El stack está pensado para pruebas: la URL es pública y tanto las invocaciones como los logs pueden generar cargos.

## Requisitos

- Linux, macOS o WSL con Bash, Git, curl y AWS CLI v2. Si estás en Windows, ejecutá todos los pasos dentro de WSL.
- Una sesión de AWS activa en una cuenta de pruebas. La identidad que despliega necesita acceso a CloudFormation y permisos para los recursos Lambda, IAM y CloudWatch Logs de la plantilla, incluida la posibilidad de pasar el rol de ejecución a Lambda si no usás un rol de servicio de CloudFormation.
- Una región con soporte para Function URLs, response streaming y el runtime Node.js que elijas. No necesitás Node.js instalado localmente ni un bucket de artefactos.

## Instalación

### 1. Cloná el repositorio

```bash
git clone https://github.com/frenchita/lambda-function-url-streaming.git
cd lambda-function-url-streaming
```

### 2. Cargá la configuración

```bash
cp .env.example .env
source .env
```

Si editás `.env`, volvé a cargarlo antes del despliegue. Las variables del ejemplo son:

| Variable | Valor de ejemplo | Cómo elegirlo |
| --- | --- | --- |
| `DEMO_REGION` | `us-east-1` | Región de AWS en la que querés crear los recursos. |
| `STACK_NAME` | `lambda-response-stream-demo` | Nombre elegido por vos, único en la cuenta y región para esta prueba. |
| `LAMBDA_RUNTIME` | `nodejs24.x` | Identificador de un runtime administrado de Node.js que Lambda admita en la región elegida. |

El archivo no lleva credenciales. Usá una sesión de AWS CLI de tu cuenta de pruebas y comprobá la identidad efectiva:

```bash
aws sts get-caller-identity --region "$DEMO_REGION" --no-cli-pager
```

### 3. Desplegá el stack

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name "$STACK_NAME" \
  --region "$DEMO_REGION" \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides Runtime="$LAMBDA_RUNTIME" \
  --no-fail-on-empty-changeset
```

## Ejecución y verificación

En la misma terminal, leé el endpoint publicado por CloudFormation:

```bash
FUNCTION_URL=$(aws cloudformation describe-stacks \
  --stack-name "$STACK_NAME" \
  --region "$DEMO_REGION" \
  --query 'Stacks[0].Outputs[?OutputKey==`FunctionUrl`].OutputValue | [0]' \
  --output text)
```

Hacé la solicitud sin el búfer de salida de curl:

```bash
curl -fsS -N --max-time 20 "$FUNCTION_URL"
```

Salida esperada, con pausas visibles entre líneas. La primera tiene que verse antes de que termine curl:

```text
chunk 1/3
chunk 2/3
chunk 3/3
```

Si las tres aparecen juntas, probá directamente contra la Function URL, sin redirigir la salida ni pasarla por otro programa. Un proxy o un consumidor que espere el cuerpo completo puede ocultar el streaming.

## Estructura

```text
.
├── .env.example   Configuración de ejemplo: región, stack y runtime.
├── .gitignore     Excluye la configuración local.
├── README.md      Despliegue, verificación y limpieza.
└── template.yaml  Infraestructura CloudFormation y handler Node.js inline.
```

## Limpieza

El borrado elimina la Function URL, la función, los permisos, el rol y el grupo de logs incluidos en el stack. Si necesitás conservar los logs, guardalos antes.

```bash
aws cloudformation delete-stack --stack-name "$STACK_NAME" --region "$DEMO_REGION"
aws cloudformation wait stack-delete-complete --stack-name "$STACK_NAME" --region "$DEMO_REGION"
```

## Solución de problemas

- `Unable to locate credentials`: iniciá la sesión de AWS CLI para el perfil correcto y volvé a verificar la identidad.
- `Requires capabilities : [CAPABILITY_IAM]`: repetí el despliegue con el flag `--capabilities CAPABILITY_IAM` incluido en el comando. El flag confirma la creación del rol, pero no reemplaza los permisos de tu identidad.
- `curl: (22) The requested URL returned error: 403`: verificá que estés consultando la URL del stack y que existan los dos permisos públicos que declara la plantilla. Si cambiaste a `AWS_IAM`, curl sin firma ya no sirve para esta prueba.
- `curl: (3) URL rejected: Malformed input to a URL function`: verificá que el despliegue terminó bien y volvé a obtener la URL con el nombre de stack y la región correctos. El resultado tiene que ser un endpoint HTTPS, no `None`.

## Licencia

Dominio público ([The Unlicense](https://unlicense.org)). Podés usar, copiar, modificar, distribuir y vender este código, para lo que quieras, sin pedir permiso y sin nombrar al autor. Ver [LICENSE](LICENSE).

---

📖 Tutorial completo: https://danielsegovia.com/tutoriales/streaming-aws-lambda-function-url/
