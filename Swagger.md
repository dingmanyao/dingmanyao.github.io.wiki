1. 官网地址：https://swagger.io
2. 选择Tools，可以看到相关的工具，点开是详细的介绍。
   Swagger Editor  是一个开源编辑器，用于在Swagger Specification中设计，定义和记录RESTful API。有在线的和本地运行的。本地运行的其实就是把项目下下来，在本地运行。
   Swagger Codegen 是一个开源代码生成器，可以通过Swagger定义的RESTful API直接构建服务器存根和客户端SDK。（好方便的东西，开发团队还是很用心的）
   Swagger UI 是一个开源项目，可以直接从API的Swagger规范直观地呈现Swagger定义的API的文档。这个就是我所需要的可以生成在线文档的东西。
   Swagger Inspector 是一个超快的API测试工具，可以轻松调用和验证基于REST、GraphQL和SOAP的Web服务，以确保它们正常工作。将您的开发工作流程无缝集成到自动保存测试历史的能力中，并立即从REST测试生成OpenAPI定义。（好流弊的东西，可能是开发团队在炫耀他们是多么的孤独寂寞）
   其他的自己看哈。
   最后一个是swagger和一些开源的整合
![]

3. 重点来说下Open Source Integrations，进入这个页面，主要是分成两个部分；一个部分是Swagger团队开发的项目，一个部分是社区开发的项目。截图如下
![]

   在Swagger-Group Projects里面有两个java的整合，后面对应的有描述，如果用的是J2EE规范做的项目，是可以用这里的项目的。（个人非常喜欢Jersey，它是官方指定的JAXRS的参考实现）
![]

   如果是springMVC的话，那就要用社区开发的项目了。下图中第一个红框：springfox
![]

4. 很不幸，项目中用的是springMVC，so，打开springfox的官网：https://springfox.github.io/springfox/，目的是要把这个集成到自己的项目中。
找到发行版本说明文档，打开之~
![]![]
   这个文档写的非常简单明了，赞一下，建议全部看完哈。你会发现它只讲了springMVC&springboot的用法，如果你的项目只是springMVC的，没有用springboot，那么你就要看11. Answers to common questions and problems。
带大家看下11. Answers to common questions and problems
![]
点击链接，把里面的例子抄一下就ok啦。访问地址就是http://localhost:port/项目名字/swagger-ui.html
5. 注意点：这里面写法很多，是springmvc&springboot是一种写法，只有springmvc是一种写法，Jersey（JAX-RS）的是一种写法。即使你的项
   目是springmvc，那写法又分配置版的和注解版的。如果你的项目是第一种，或者最后一种，都还好，官方文档说的很清楚。要是第二种，只是
   springmvc的项目，就很恶心了，嗯，是的。或者你还可以用swagger-maven插件，用插件就是免去了写java类了。注意版本的问题，我这里用的
   是springfox-2.7.0版本，它要求spring的版本在4.1.5以上。你要是spring版本低，那就用低版本的swagger。