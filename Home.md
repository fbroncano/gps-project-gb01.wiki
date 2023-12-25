# Entrega Quinta: Uso de Sonar Cloud.
## Conexión de SonarCloud con GitHub.
En primer lugar, se debe conectar la cuenta de GitHub con la de SonarCloud, se registra la organización y accede al repositorio público que del que se ha realizado el fork. Tras ello, se maneja el nuevo método de análisis. En la siguiente figura se debe seleccionar _GitHub Action_.

![image](https://github.com/fbroncano/gps-project-gb01/assets/91798739/ac7ed1c0-83ef-4127-8f7c-6a518fcad624)

Se debe aplicar una GitHub Action para configurar el Token de Acceso al repositorio. Se siguen los siguentes pasos:
![image](https://github.com/fbroncano/gps-project-gb01/assets/91798739/ebeb0964-92c4-452e-83f5-19927b9d2063)

Y en GitHub se debe crear una nueva _Action_ con el siguiente código:
```
name: SonarCloud
on:
  push:
    branches:
      - main
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  build:
    name: Build and analyze
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0  # Shallow clones should be disabled for a better relevancy of analysis
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: 17
          distribution: 'zulu' # Alternative distribution options are available
      - name: Cache SonarCloud packages
        uses: actions/cache@v3
        with:
          path: ~/.sonar/cache
          key: ${{ runner.os }}-sonar
          restore-keys: ${{ runner.os }}-sonar
      - name: Cache Gradle packages
        uses: actions/cache@v3
        with:
          path: ~/.gradle/caches
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle') }}
          restore-keys: ${{ runner.os }}-gradle
      - name: Build and analyze
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Needed to get PR information, if any
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: ./gradlew build sonar --info
```

## Primer análisis de SonarCloud
El primer análisis realizado arroja los siguientes resultados:
![sonarcloud1](https://github.com/fbroncano/gps-project-gb01/assets/91798739/e1600323-33fc-4f8c-af0c-e2ad7788d3b3)

## Corrección de los errores
Se han hecho 5 correciones sobre el código:
- Se han eliminado tres _imports_ dentro del fichero `BuscarAdapter.kt`
- Se han modificado dos `if () {return}` a `return if () {}`

Entre estos errores suman cinco incidencias resueltas. Para corregir estas incidencias se han pasado a la rama `develop`, se han solventado los 5 errores y se ha hecho un _commit_ con los cambios. Se hace un _merge_ de _develop_ a _main_ y se corre la integración continua. Se han solventado cinco errores en la revisión de _SonarCloud_ y se observa que hay cinco hediondeces de código menos. Los resultados de la integración continua son correctos.
![image](https://github.com/fbroncano/gps-project-gb01/assets/91798739/cbd5f0b7-cdb8-44e4-bb25-3ec1417d4693)

