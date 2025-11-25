# GlobalLocker Marketplace

## Descripción general
**GlobalLocker Marketplace** es una plataforma móvil que simula una experiencia de compra internacional. Permite a los usuarios explorar productos globales y gestionar la logística de envío mediante un sistema inteligente de **casilleros virtuales**.

El sistema se conecta automáticamente con la opción de casillero virtual más adecuada según la ubicación del usuario y sus preferencias (economía vs. velocidad), simplificando la logística global. Además, integra un **asistente con Inteligencia Artificial** en el perfil del usuario para brindar soporte y guiar en el uso de la aplicación.

## 🚀 Problema que resuelve
Comprar en el extranjero suele ser complicado por:
* La dificultad para elegir el proveedor de casillero adecuado.
* La falta de claridad en los tiempos de envío y costos logísticos.
* La ausencia de soporte inmediato para entender el proceso de importación.

**GlobalLocker Marketplace** resuelve esto centralizando la tienda y la gestión logística en una sola app, simulando todo el proceso de envío internacional de manera transparente.

## Propuesta de valor
1.  **Optimización Logística:** El sistema permite elegir entre casilleros "económicos" (más lentos) o "rápidos" (más costosos) según la necesidad del usuario.
2.  **Soporte Inteligente (IA):** Un asistente virtual integrado capaz de conversar con el usuario para resolver dudas sobre la app en cualquier momento.
3.  **E-commerce Completo:** Desde la categorización de productos hasta el historial de pedidos, ofreciendo un entorno seguro para los flujos de compra.

## Flujo de uso
1.  **Registro y Autenticación:**
    * El usuario inicia sesión (Login) o crea una cuenta nueva (Register) mediante correo electrónico.
2.  **Inicio y Exploración (Home):**
    * Acceso al catálogo de artículos publicados por vendedores.
    * Uso de **categorías** para filtrar y buscar productos específicos.
3.  **Detalles y Selección de Casillero:**
    * Al seleccionar un producto, se muestra su foto, descripción y precio.
    * El usuario selecciona su país de ubicación actual.
    * El usuario elige el país del casillero según su preferencia: opción **económica** u opción **rápida**.
4.  **Carrito de Compras (Shopping Cart):**
    * Visualización de los productos seleccionados.
    * Cálculo del valor total de la orden (suma de productos).
    * Ejecución de la compra.
5.  **Historial de Pedidos (Order History):**
    * Sección dedicada donde el usuario puede ver la lista de todos los pedidos que ha realizado anteriormente.
6.  **Perfil y Soporte (My Profile):**
    * Visualización y edición de datos de usuario (nombre, correo) y avatar/foto de perfil.
    * Acceso al apartado **Help & Support**, donde una IA conversa con el usuario para ayudarle con cualquier duda sobre la aplicación.

## Características principales del MVP (2 semanas)
* **Gestión de Logística:** Selección interactiva de países y tipos de casillero (Lento/Económico vs. Rápido/Caro).
* **Asistente de Soporte con IA:** Chatbot integrado en el perfil para asistencia al usuario.
* **Carrito de Compras:** Gestión de artículos y cálculo de totales.
* **Historial de Compras:** Visualización persistente de órdenes pasadas.
* **Gestión de Perfil:** Personalización de avatar y/o foto de perfil del usuario.
* **Autenticación:** Sistema de Login y Registro seguro.

## Público objetivo
* Usuarios interesados en realizar compras internacionales sin riesgos.
* Personas que desean obtener los beneficios de la logística de casilleros virtuales.
* Usuarios que buscan probar una app de marketplace integrada con asistencia por IA.


## PROJECT CRITERIA

A continuación se presentan los criterios del proyecto, ajustados al alcance y tiempo de desarrollo (2 semanas).

### 1. REQUIREMENTS

**Funcionales**
* Registro e inicio de sesión (Login/Register).
* Visualización de productos por categorías en el Home.
* Selección de país y tipo de casillero en el detalle del producto.
* Carrito de compras con suma total de la orden.
* Historial de pedidos accesible para el usuario.
* Edición de perfil y avatar.
* **Chat de Soporte:** Integración con IA para responder dudas del usuario.

**No funcionales**
* **Disponibilidad:** 95% durante pruebas.
* **Rendimiento:** Navegación fluida entre pantallas (Home -> Detalle -> Cart).
* **Compatibilidad:** iOS y Android (React Native).
* **Usabilidad:** Interfaz clara e intuitiva.

### 2. USER STORIES
* **Como usuario nuevo,** quiero registrarme y luego loguearme para entrar a la app.
* **Como comprador,** quiero buscar productos por categorías en el Home.
* **Como comprador,** quiero elegir si prefiero un envío económico o rápido al seleccionar mi casillero.
* **Como comprador,** quiero ver el total de mi orden en el carrito antes de "comprar".
* **Como comprador,** quiero ver mi historial para saber qué he pedido antes.
* **Como usuario,** quiero ir a mi perfil para cambiar mi avatar o hablar con la IA si tengo dudas.

### 3. SUCCESS CRITERIA
* El registro y login permiten el acceso correcto al Home.
* La compra guarda correctamente el pedido en el Historial.
* El chat de IA responde coherentemente a las dudas del usuario.
* La navegación entre pantallas no presenta bloqueos.

### 4. RISKS
* Dificultades en la integración de la API para el chat de IA.
* Problemas de renderizado de imágenes o avatares en diferentes dispositivos.
* Tiempo limitado para pulir el diseño visual (UI).

### 5. CONSTRAINTS
* **Tiempo:** 2 semanas de desarrollo.
* **Tecnología:** React Native + Supabase.
* **Alcance:** Pagos y envíos simulados (sin pasarela de pago real ni conexión bancaria).


## Stack Tecnológico
* **Frontend:** React Native (Expo Go).
* **Backend:** Supabase (Auth, Database, Storage).
* **Lenguaje:** TypeScript.
* **IA:** Integración de API para el módulo de Help & Support.

## Figma del Proyecto
- [Link del Figma](https://www.figma.com/proto/eDQvLQ79xeKvJn3bxUwznV/mobile?node-id=1-60&t=fWsnQZHWEpicsV0B-1)


© 2025 GlobalLocker Marketplace. Todos los derechos reservados.
