# Why?
If you need to customize a datatype mapping for some reason, you can create your own Mapper<T> implementation

# Example: Java 8 LocalDate to/from java.sql.Date
Hint: if you have an updated JDBC driver you don't need to do this by hand as mapping to `java.time.LocalDate` should work out of the box. 

## Implementing the org.sql2o.converters.Converter interface
```java
    package org.example;
    ...
    public class LocalDateConverter implements Converter<LocalDate> {
        @Override
        public LocalDate convert(final Object val) throws ConverterException {
            if (val instanceof java.sql.Date) {
                return ((java.sql.Date) val).toLocalDate();
            } else {
                return null;
            }
        }

        @Override
        public Object toDatabaseParam(final LocalDate val) {
            if (val == null) {
                return null;
            } else {
                return new java.sql.Date(val.atStartOfDay().toInstant(ZoneOffset.UTC).toEpochMilli());
            }
        }
    }
```
## Recommended mechanism for enabling the converter: use the service loader mechanism 
As Sql2o use the standard Java service loader mechanism, enabling a new Converter is easy:
1. In the META-INF/services folder in your classpath (src/main/resources/service for Maven-based projects) add an empty text file called `org.sql2o.converters.ConvertersProvider`
2. Add the name of your custom converter class to a single line followed by a line-feed. For the example above, we would add: `org.example.LocalDateConverter`
3. Inititialize Sql2o in a standard manner: `new Sql2o(datasource)` 
4. Your custom Converter implementation will used for converting `java.sql.Date` to `java.time.LocalDate` fields
Note: you may add multiple Converters to the `org.sql2o.converters.ConvertersProvider`-file

## Alternative 2: Enable your custom converter by adding it to a NoQuirks instance at instantiation time
Example:
```java
    final Map<Class, Converter> mappers = new HashMap<>();
    mappers.put(LocalDate.class, new LocalDateConverter());
    final Sql2o database = new Sql2o(embeddedDatabaseRule.getDataSource(),
                                     new NoQuirks(mappers));
```
