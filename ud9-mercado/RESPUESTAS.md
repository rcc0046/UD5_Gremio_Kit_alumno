# Respuestas · UD9 Mercado del Gremio

## Paso 3 · Modos de fetch

1. **Con `FETCH_NUM`, ¿qué índice tiene la primera columna? El temario dice `$row[1]`: ¿es correcto?**
   No es correcto. En PHP los arrays indexados numéricamente empiezan en `0`, por lo que con `PDO::FETCH_NUM` la primera columna es `$row[0]` y la segunda es `$row[1]` (como se comprueba en `03_fetch.php`).

2. **¿Qué modo usarías para rellenar un `<select>` con `id` y `nombre`?**
   Usaría `PDO::FETCH_KEY_PAIR` con `fetchAll(PDO::FETCH_KEY_PAIR)` sobre una consulta de dos columnas (`SELECT id, nombre FROM objetos ...`), ya que devuelve directamente un array asociativo `[id => nombre]` listo para recorrer y generar los `<option>`.

---

## Paso 5 · Inyección SQL y login seguro

**¿Por qué entra el login inseguro con los dos ataques?**

En `AventureroModelo::loginInseguro()` los valores del usuario se concatenan directamente dentro de la cadena SQL:

- **Usuario `admin' -- ` (con espacio al final) y cualquier contraseña:**
  La consulta enviada a MySQL queda así:
  ```sql
  SELECT id, usuario FROM legado_usuarios
   WHERE usuario = 'admin' -- ' AND password = '...'
  ```
  La comilla simple `'` cierra el literal `'admin'` y la secuencia `-- ` (con un espacio detrás, comentario de línea en MySQL) anula el resto de la consulta, ignorando la comprobación `AND password = '...'`. Por eso inicia sesión como `admin` sin conocer la contraseña.

- **Contraseña `' OR '1'='1`:**
  La consulta queda así:
  ```sql
  SELECT id, usuario FROM legado_usuarios
   WHERE usuario = '...' AND password = '' OR '1'='1'
  ```
  Por precedencia de operadores, `AND` se evalúa antes que `OR` (`(usuario = '...' AND password = '') OR ('1'='1')`). Como `'1'='1'` siempre es verdadero, la condición global se cumple y devuelve una fila aunque las credenciales no existan.

En el **login seguro** (`AventureroModelo::login()`), ninguno de los ataques funciona porque el nombre de usuario viaja separado de la consulta SQL mediante una sentencia preparada (`?`), de modo que MySQL busca literalmente un usuario con ese texto, y la contraseña se valida en PHP con `password_verify()` contra el `password_hash`.

---

## Paso 6 · La compra como transacción

**¿Qué ha pasado al marcar «Simular fallo» + «SIN transacción»?**

Sin transacción, MySQL opera en modo **autocommit**: cada sentencia SQL se confirma de inmediato al ejecutarse. Al producirse la excepción simulada justo después del `UPDATE aventureros`, el descuento de oro ya había quedado guardado de forma permanente, pero las tres operaciones siguientes (`UPDATE objetos`, `INSERT INTO zurron` e `INSERT INTO compras`) no llegan a ejecutarse y no hay ningún `rollBack()` que deshaga el cobro.

Como resultado, la base de datos queda **inconsistente**: Lío pierde el oro, pero el stock del objeto no baja, no recibe el objeto en su zurrón y la compra no queda registrada. Con la transacción activada (`beginTransaction()`, `SELECT ... FOR UPDATE`, `commit()` y `rollBack()` en el `catch`), o se aplican las cuatro escrituras juntas o se deshacen todas.

---

## Notas adicionales de comprobación (Pasos 2 y 4)

- **Paso 2 (`?orden=nombre;DROP TABLE objetos`):** No provoca inyección SQL porque `ObjetoModelo::listar()` selecciona la cláusula `ORDER BY` de una lista blanca cerrada (`self::ORDENES`); al no existir esa clave, aplica por defecto `nombre ASC`.
- **Paso 4 (`Martillo <b>de</b> Thor` y edición sin cambios):** Las etiquetas HTML se muestran como texto literal gracias a la función `e()` (`htmlspecialchars` con `ENT_QUOTES` y `UTF-8`). Al editar un objeto sin modificar ningún campo, `actualizar()` devuelve `rowCount() === 0` (normalizando la descripción vacía a `NULL` para mantener coherencia con la base de datos).

---

## Qué me ha costado más y cómo lo he resuelto

- **Control de transacciones y relanzado de excepciones (`comprar()`):** Vigilar el orden entre `beginTransaction()`, los bloqueos `SELECT ... FOR UPDATE`, `commit()` y el bloque `catch (Throwable $ex)` comprobando `inTransaction()` antes de llamar a `rollBack()` y volver a lanzar la excepción (`throw $ex`) para que `06_comprar.php` muestre el error real en pantalla.
- **Importación CSV (`importarCsv()`):** Eliminar el BOM UTF-8 (`\xEF\xBB\xBF`) de la primera columna de la cabecera, validar el número de columnas antes de `array_combine()`, acumular errores por número de línea sin abortar el bucle para informar de todos los fallos del fichero, y distinguir entre inserciones (`rowCount() === 1`) y actualizaciones (`rowCount() === 2`) dentro de una única transacción con `rollBack()` si hay errores.

---

## Capturas de pantalla

> **Pendiente antes de enviar en Canvas:** añade aquí las capturas reales tomadas desde `http://localhost:8080/ud9-mercado/` en tu entorno `docker-lamp-dwes`.

- **Paso 1 · Conexión (`01_conexion.php`):** _[Añadir captura]_
- **Paso 2 · Catálogo con filtros (`02_catalogo.php`):** _[Añadir captura]_
- **Paso 4 · CRUD de objetos (`04_objetos.php`):** _[Añadir captura]_
- **Paso 5 · Inyección SQL y login seguro (`05_login.php`):** _[Añadir captura]_
- **Paso 6 · Compra con transacción (`06_comprar.php`):** _[Añadir captura]_
- **Paso 7 · Importación CSV (`07_csv.php`):** _[Añadir captura]_

---

## Uso de IA

_[Indicar aquí si se ha utilizado el cuaderno de NotebookLM del profesor u otra herramienta conforme a las reglas del módulo.]_
