---
title: Preparación para generar un borrador
sidebar_position: 2
slug: /preparing-for-ai-drafting
---

## Regístrese para generar borradores {#c01e77600a3b440ead3f1b816837d614}

Para generar borradores en Forja de Escritura, haga clic en el botón "Generar borrador" en el menú principal. A continuación, haga clic en el botón "Regístrese para generar borradores" y rellene el formulario que se abre para obtener acceso a su proyecto. Los proyectos de retrotraducción están activados por defecto y no necesitan rellenar el formulario.

:::note

Si ha creado un proyecto Paratext separado sólo para almacenar borradores generados, asegúrese de registrarse en su proyecto de traducción principal. No se registre desde el proyecto de almacenamiento. Los borradores pueden ser guardados en otro proyecto, pero deben ser generados a partir de su proyecto principal para que el modelo aprenda de su trabajo de traducción.

:::

![](./sign_up_for_drafting.png)

Después de rellenar el formulario, el equipo de Scripture Forge revisará su solicitud y trabajará para encontrar la mejor configuración para su proyecto. Se le proporcionará uno o más borradores para revisar. Si decide que la generación de borradores es adecuada para su proyecto, el equipo habilitará la generación de borradores en su proyecto y le guiará en el proceso de selección de los ajustes que hayan resultado mejores.

## Configurando el borrador {#26e1244e99c0459bad277d7cff4417b8}

Una vez que se haya habilitado la redacción de su proyecto, el botón "Inscribirse en la redacción" se sustituirá por un botón "Configurar fuentes". Haga clic en este botón para seleccionar los proyectos que se utilizarán como fuente para su borrador.

![](./configure_sources_button.png)

### Elegir los proyectos de referencia

El proyecto de referencia se utiliza para entrenar el modelo lingüístico. Por lo general, este es el proyecto al que se refiere con más frecuencia mientras traduce, pero en algunos casos puede obtener mejores resultados utilizando un proyecto diferente. Algunos proyectos pueden seleccionar un segundo proyecto de referencia. Un caso de uso común es seleccionar su traducción inversa como segundo proyecto de referencia.

Cada proyecto es diferente, así que siga las instrucciones que haya recibido del equipo de incorporación.

![](./configure_sources_draft_reference.png)

### Añadir datos de entrenamiento

Scripture Forge utiliza la traducción completa de tu proyecto para entrenar el modelo de lenguaje. Para añadir más datos de entrenamiento, sube una hoja de cálculo en la sección **Datos de entrenamiento adicionales (opcional)**. Escribe una frase en el idioma de origen en la primera columna y su traducción al idioma de tu proyecto en la segunda columna de cada fila.

### Eligiendo el proyecto fuente

Bajo **Fuente**, selecciona el proyecto del que quieres que el borrador sea traducido. Esto puede ser un proyecto de Paratext o un recurso de Biblioteca Bíblica Digital. Comience a escribir el nombre del proyecto (o el nombre abreviado del proyecto), y la lista se filtrará para mostrar sólo los proyectos que coincidan. Haz clic en el proyecto que quieras utilizar como fuente.

![](./configure_sources_draft_source.png)

### Confirmando los idiomas

Comprueba que el código de idioma que aparece para cada proyecto o recurso coincida con el idioma de su texto. Puedes cambiar el código de idioma de un proyecto en Paratext en **Configuración del proyecto > Propiedades del proyecto > Idioma**.

Una vez que los códigos sean correctos, marca la casilla **Todos los códigos de idioma son correctos** y haz clic en **Guardar y sincronizar**. Cuando los proyectos hayan terminado de sincronizarse, haz clic en **Cerrar** para volver a la página **Generar borrador**.

![](./configure_sources_confirm_languages.png)