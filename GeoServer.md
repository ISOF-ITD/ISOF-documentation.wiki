# Geoserver inställningar.

## CORS Inställningar för web/Jetty
CORS can vara problem med GeoServer och vectortiles.

Inställningar i `webapps/geoserver/WEB-INF/web.xml`:

```xml
<filter>
  <filter-name>cross-origin</filter-name>
  <filter-class>org.eclipse.jetty.servlets.CrossOriginFilter</filter-class>
  <init-param>
      <param-name>allowedOrigins</param-name>
      <param-value>*</param-value>
  </init-param>
  <init-param>
      <param-name>allowedMethods</param-name>
      <param-value>*</param-value>
  </init-param>
  <init-param>
      <param-name>allowedHeaders</param-name>
      <param-value>*</param-value>
  </init-param>
</filter>
<filter-mapping>
    <filter-name>cross-origin</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```
För CORS filter att fungera måste jetty-servlets-9.2.13.v20150730.jar finnast i lib mappen (finns här: [http://repo1.maven.org/maven2/org/eclipse/jetty/jetty-servlets/]).