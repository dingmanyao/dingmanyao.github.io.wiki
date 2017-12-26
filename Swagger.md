1. 官网地址：https://swagger.io
2. 选择Tools，可以看到相关的工具，点开是详细的介绍。
   Swagger Editor  是一个开源编辑器，用于在Swagger Specification中设计，定义和记录RESTful API。有在线的和本地运行的。本地运行的其实就是把项目下下来，在本地运行。
   Swagger Codegen 是一个开源代码生成器，可以通过Swagger定义的RESTful API直接构建服务器存根和客户端SDK。（好方便的东西，开发团队还是很用心的）
   Swagger UI 是一个开源项目，可以直接从API的Swagger规范直观地呈现Swagger定义的API的文档。这个就是我所需要的可以生成在线文档的东西。
   Swagger Inspector 是一个超快的API测试工具，可以轻松调用和验证基于REST、GraphQL和SOAP的Web服务，以确保它们正常工作。将您的开发工作流程无缝集成到自动保存测试历史的能力中，并立即从REST测试生成OpenAPI定义。（好流弊的东西，可能是开发团队在炫耀他们是多么的孤独寂寞）
   其他的自己看哈。
   最后一个是swagger和一些开源的整合
![](https://wiki.sankuai.com/download/attachments/1269515864/image2017-12-26%2016%3A38%3A10.png?version=1&modificationDate=1514279652000&api=v2)

3. 重点来说下Open Source Integrations
进入这个页面，主要是分成两个部分；一个部分是Swagger团队开发的项目，一个部分是社区开发的项目。截图如下
![](https://wiki.sankuai.com/download/attachments/1269515864/image2017-12-26%2017%3A1%3A24.png?version=1&modificationDate=1514279652000&api=v2)

在Swagger-Group Projects里面有两个java的整合，后面对应的有描述，如果用的是J2EE规范做的项目，是可以用这里的项目的。（个人非常喜欢Jersey，它是官方指定的JAXRS的参考实现）
![](https://wiki.sankuai.com/download/attachments/1269515864/image2017-12-26%2017%3A6%3A55.png?version=1&modificationDate=1514279652000&api=v2)

如果是springMVC的话，那就要用社区开发的项目了。下图中第一个红框：springfox
![](https://wiki.sankuai.com/download/attachments/1269515864/image2017-12-26%2017%3A13%3A12.png?version=1&modificationDate=1514279652000&api=v2)

很不幸，项目中用的是springMVC，so，打开springfox的官网：https://springfox.github.io/springfox/