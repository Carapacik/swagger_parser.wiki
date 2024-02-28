Swagger Parser is a Dart package that takes an OpenApi definition file and generates REST clients based on **retrofit** and data classes for your project.

* Supports OpenApi v2, v3.0 and v3.1
* Can generate files from `JSON` and `YAML` format
* Generation by definition link or from file
* Support for multiple definitions
* Supports **Dart** and **Kotlin**
  * Serializers supported for _dart_:  
    * [json_serializable](https://pub.dev/packages/json_serializable)
    * [freezed](https://pub.dev/packages/freezed)
    * [dart_mappable](https://pub.dev/packages/dart_mappable)
  * Serializers supported for _kotlin_:
    * [moshi](https://github.com/square/moshi)