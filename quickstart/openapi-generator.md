---
description: >-
  Create SDKs from Emporix API specifications for seamless integration with the
  Commerce Engine using OpenAPI Generator.
icon: display-code
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
---

# OpenAPI Generator

To tailor Emporix Commerce Engine to your needs, you can use the OpenAPI Generator. The tool generates code from the API reference specifications.

You can use the generated code to create a Software Development Kit (SDK) for Emporix services, and then integrate the SDK into your codebase to build your platform with the Commerce Engine.

### Prerequisites

Make sure you have the following tools installed:

* maven - version 3.5.4\_1 or higher
* Java - version 17.0 or higher

### Installing

Download the Maven project OpenAPI Generator and unpack it in a relevant destination.

{% file src="../.gitbook/assets/apireference-client-generator.zip" %}
OpenAPI Generator Maven project (ZIP)
{% endfile %}

### Using OpenAPI Generator

1. Download Emporix OpenAPI reference documentation for all Commerce Engine services from the [Emporix API](api-intro.md).
2. For the service of your interest, copy its API reference yml file to the `src/main/resources/apis` directory.

{% hint style="warning" %}
The file has to be named as `api.yml`.\
If you want to choose a different name for the file, adjust the `pom.xml` by pointing to the right file name in the `<inputSpec></inputSpec>` property.
{% endhint %}

3. In the command-line tool, open `apireference-client-generator` and run

```
mvn clean compile
```

**Result:** This command generates the code out of API reference documentation in the `target` directory. You can see the generated classes under `/target/generated-sources/openapi/src/`.

<figure><img src="../.gitbook/assets/openapi_gen.png" alt="Generated classes in the target directory" width="318"><figcaption><p>Generated classes</p></figcaption></figure>
 
