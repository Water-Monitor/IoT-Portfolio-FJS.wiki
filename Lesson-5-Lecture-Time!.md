In the last part of the lesson, we watched videos and had to answer a few questions about IoT in general and different frameworks.

## **First Video:** Discussing the Challenges of IoT
_What are the key challenges?_
* All IoT systems have to work with each other. Therefor, integration is a huge challenge since there are already so many different kind of standard and levels.
* Cost are in general a big challenge. Solving the integration means also high costs.
* Low bandwidth, connectivity, ...

_What is/are generic solution(s) for it?_
* Hybrid integration platform hip

_Two examples for used pattern:_
* Filtering
* Observer pattern

_Optional: Definition/relation of cloud, edge, fog:_
* The all are a device to device communication

_Optional: Advantages of edge/fog computing:_
* They keep data closer to the edge


***
## Second Video: Differnet Frameworks for IoT
_What are the different categories of presented frameworks?_
* data pipelines, streaming, process-engine

_What are the main features of each category?_
* data-pipelines: transferring data
* streaming: looks at windows and sliding data
* process: integration

_Example of application:_
* Edge integration

_Example of available tools:_
* nifi
* flink
* samza
* spark
* storm


***
## Third Video: The available tools
_Common features:_
* Open Source
* Connectivity
* Web UI for visual coding
* Deployable

_Target audience:_
* Developers, "for human beings", integration specialists

_Advantages of each:_
* **Kura:** Open Source, integration framework, best of breed ideas
* **Apache camel:** Open Source, integrate with different technologies, leverage gateway kura
* **Node-Red:** Open Source, interconnectable, great visual design, great for developing web ui, easy-to-start, use it everywhere, shareable

_Disadvantages of each:_
* **Kura  & apache camel:** not easy to set up, hard to use, needs configuration before starting
* **Node-Red:** no binaries, you have to install runtime on the device, only good on raspberry pi, cannot do 'easily' powerful things.
