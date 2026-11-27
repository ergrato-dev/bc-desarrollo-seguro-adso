# 03. Autorización y datos

## Control de acceso (OWASP Top 10 A01)

- Decide el permiso **en el backend**, en cada endpoint. Ocultar un botón no protege nada.
- Comprueba que el recurso pedido pertenece al usuario (evita IDOR: cambiar un id en la URL no debe
  dar acceso a datos ajenos).
- Niega por defecto: un rol nuevo no hereda permisos que nadie le asignó.

## Consultas a la base de datos (CWE-89)

- Usa el ORM o parámetros enlazados. Nunca concatenes datos del usuario en SQL.
- Si necesitas SQL textual, solo con nombres fijos del código y valores como parámetros; deja la
  excepción anotada para la herramienta de análisis con su motivo.

## Registros (CWE-532)

- Nunca registres contraseñas, tokens, códigos MFA ni datos personales completos.
- Un manejador de errores global devuelve un mensaje genérico; el detalle va al registro, no a la
  pantalla.

## Datos personales

- Recoge solo lo necesario y explica para qué (aviso de privacidad y consentimiento).
- Prefiere la baja lógica a borrar registros que otras partes referencian.

## Cómo comprobarlo

Una prueba por rol que intente leer y modificar recursos de otro usuario y espere 403 o 404.
