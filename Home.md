Welcome to the SoapClientTypeSerializer wiki!

Work in progress ...

The first version of SoapClientTypeSerializer was created in 2007 as a solution to great startup performance issues with our Microsoft.NET Windows Forms client. In our project we used web services to communicate with an j2ee application server. We implemented more than 20 web services, each for one aspect of our business logic.
Application startup was very slow because instantiation of one individual web service proxy took about 5-10 seconds and at least 5 web services were required for application startup. The startup time of our client typically was 30 - 45 seconds.

After some analysis I found the reason for the performance issues. Even though Microsofts tool sgen can be used to precompile the web service types, on-demand compilation of the soap client types (SoapHttpClientProtocol classes) cannot be optimized. So I had the idea to also precompile the soap client types. Unfortunately this was no easy task because the corresponding microsoft framework classes were not built to support this kind of precompilation.
But after several days of research and experiment I found a working solution. The time to load all 25 precompiled soap client types dopped to 2 seconds. 

More details and discusssions can be found in the msdn forum: https://social.msdn.microsoft.com/Forums/en-US/68f9c246-ebfb-4c98-8101-131b70c495ec/webservice-proxy-performance-issues?forum=asmxandxml.