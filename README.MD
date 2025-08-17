Simular flujo de datos desde un crm/erp,con MinIO (S3 local) y Trino para hacer consultas SQL sin necesidad de HDFS.

Componentes:

MinIO → almacenamiento de objetos estilo S3.

Trino (PrestoSQL) → motor SQL distribuido.

Hive Metastore o Glue Catalog (en este caso un container con Hive Metastore) para catálogos de tablas.