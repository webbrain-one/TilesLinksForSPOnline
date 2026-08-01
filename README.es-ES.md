

# Solución Personal Links

## 📝 Descripción

Esta solución proporciona funcionalidad que puede agregarse a cualquier página de SharePoint (también como página completa de webpart) o como aplicación personal en Teams y como pestaña de Teams. La solución está compuesta por los siguientes componentes (partes), los cuales pueden encontrarse en catálogos separados:

- [Webpart](https://github.com/Adam-it/TilesLinksForSPOnline/tree/master/Webpart) - este es el componente principal de la solución. Proporciona una vista personalizada para los enlaces. Ofrece una manera alternativa de navegación que el usuario puede crear para acceder a contenidos que le sean importantes. El webpart puede agregarse como aplicación personal de Teams y como pestaña de Teams. Los enlaces del usuario se guardan en un archivo json en la carpeta del catálogo de aplicaciones de su OneDrive.

![](Webpart/images/1.gif)

![](Webpart/images/2.gif)

![](Webpart/images/3.gif)

- [AdminSite](https://github.com/Adam-it/TilesLinksForSPOnline/tree/master/AdminSite) - este es un script de configuración en PowerShell que utiliza [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/) para crear un sitio de SharePoint con una lista que almacenará los enlaces predeterminados. Estos elementos se utilizan luego en el webpart como propuestas de enlaces que el usuario puede agregar a su lista personal.
- [Extension](https://github.com/Adam-it/TilesLinksForSPOnline/tree/master/Extension) - esta solución tiene dos componentes. Un Application Customizer que agregará un encabezado en cada página de SharePoint con un botón que permitirá añadir el enlace de la página actual como un nuevo enlace personal, y un Command Set que se agregará a cada lista y biblioteca de SharePoint, permitiendo añadir un enlace al elemento seleccionado actualmente como un nuevo enlace personal.
 
![](Extension/images/1.gif)
 
![](Extension/images/2.gif)


En el futuro, quiero ampliarlo con extensiones para sitios y listas que permitirán agregar un enlace personal desde cualquier punto de SharePoint, y con algún tipo de aplicación administrativa (quizás una aplicación de consola u otra 🤔) que permita añadir enlaces no eliminables para otros usuarios por parte de la empresa. 

Este tipo de solución ofrece una navegación personalizada adicional para un portal intranet, la cual los usuarios pueden crear por sí mismos. 


## 💡 Contribuciones

Claro que sí. Si tienes ideas para nuevas funciones o comentarios, crea un issue en la [lista de issues](https://github.com/Adam-it/TilesLinksForSPOnline/issues).

## 🧑‍💻 Tecnologías

[SPFx 1.16.1](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/release-1.16.1)

## ⚠ Descargo de responsabilidad

Este código se proporciona tal cual, sin garantía de ningún tipo, ya sea expresa o implícita, incluyendo garantías implícitas de idoneidad para un propósito particular, comerciabilidad o no infracción.
