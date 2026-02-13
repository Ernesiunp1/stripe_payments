# Payment Service Integration
Este proyecto es un servicio de procesamiento de pagos robusto y extensible escrito en Python. Utiliza una arquitectura basada en protocolos para permitir la integración de múltiples pasarelas de pago (actualmente implementa Stripe) y diversos canales de notificación.

🚀 Características
Procesamiento de Pagos: Soporte para transacciones únicas mediante Stripe.

Suscripciones: Gestión de pagos recurrentes y creación de clientes en Stripe.

Reembolsos: Capacidad para procesar devoluciones de transacciones.

Notificaciones Flexibles: Sistema de notificaciones intercambiable (Email y SMS).

Validación de Datos: Validación estricta de datos de cliente y pago mediante Pydantic.

Registro de Auditoría: Log detallado de todas las transacciones y reembolsos en archivos locales.

🛠️ Requisitos Previos
Python 3.8+

Cuenta de Stripe

Clave de API secreta de Stripe

📦 Instalación
Clona el repositorio:


```Bash

git clone <tu-url-del-repositorio>
cd payment_service

```

Instala las dependencias:
```Bash
pip install stripe pydantic python-dotenv
```

Configura las variables de entorno:
Crea un archivo .env en la raíz del proyecto:

```Fragmento de código
STRIPE_API_KEY=tu_sk_test_...
STRIPE_PRICE_ID=tu_price_id_...
```

# 🏗️ Estructura del Proyecto

**service.py:**  El núcleo del sistema que orquestra la validación, el procesamiento y las notificaciones.

**processors/:** Contiene la lógica para Stripe, procesadores locales y de prueba.

***notifiers/:*** Implementaciones para el envío de confirmaciones por Email o SMS.

**validators/:**  Lógica de validación de negocio para clientes y montos.

**commons/:** Modelos de datos compartidos (Pydantic).

```
├── 📁 src
│   └── 📁 payment_service
│       ├── 📁 commons
│       │   ├── 🐍 __init__.py
│       │   ├── 🐍 contact.py
│       │   ├── 🐍 customer.py
│       │   ├── 🐍 payment_data.py
│       │   └── 🐍 payment_response.py
│       ├── 📁 loggers
│       │   ├── 🐍 __init__.py
│       │   └── 🐍 transaction.py
│       ├── 📁 notifiers
│       │   ├── 🐍 __init__.py
│       │   ├── 🐍 email.py
│       │   ├── 🐍 notifier.py
│       │   └── 🐍 sms.py
│       ├── 📁 processors
│       │   ├── 🐍 __init__.py
│       │   ├── 🐍 local_processor.py
│       │   ├── 🐍 offline_processor.py
│       │   ├── 🐍 payment.py
│       │   ├── 🐍 recurring.py
│       │   ├── 🐍 refunds.py
│       │   └── 🐍 stripe_processor.py
│       ├── 📁 validators
│       │   ├── 🐍 __init__.py
│       │   ├── 🐍 customer.py
│       │   └── 🐍 payment.py
│       ├── 🐍 main.py
│       └── 🐍 service.py
├── ⚙️ .gitignore
├── 📝 README.md
├── ⚙️ pyproject.toml
└── 📄 uv.lock
```


# 💻 Uso Básico
Puedes ver un ejemplo de implementación en el archivo main.py. Aquí tienes un resumen de cómo inicializar el servicio:

```Python

from payment_service.service import PaymentService
from payment_service.processors import StripePaymentProcessor
from payment_service.notifiers import EmailNotifier
from payment_service.validators import CustomerValidator, PaymentDataValidator
from payment_service.loggers import TransactionLogger

# 1. Inicializar componentes
stripe_processor = StripePaymentProcessor()
notifier = EmailNotifier()
logger = TransactionLogger()

# 2. Configurar el servicio
service = PaymentService(
    payment_processor=stripe_processor,
    notifier=notifier,
    customer_validator=CustomerValidator(),
    payment_validator=PaymentDataValidator(),
    logger=logger
)

# 3. Procesar una transacción
# El servicio validará los datos, cobrará vía Stripe, enviará un email y registrará el log.
```

# 🔧 Extensibilidad
Gracias al uso de Protocols, puedes añadir un nuevo procesador de pagos simplemente heredando de PaymentProcessorProtocol e implementando el método process_transaction.

Instrucciones de implementación
Archivo .env: Asegúrate de que el archivo .env esté en la raíz para que StripePaymentProcessor pueda cargar las claves correctamente mediante load_dotenv().

Logs: El sistema creará automáticamente un archivo llamado transactions.log en el directorio de ejecución para guardar el historial.

Pruebas: Puedes usar LocalPaymentProcessor o OfflinePaymentProcessor para realizar pruebas de integración sin realizar cargos reales en Stripe.