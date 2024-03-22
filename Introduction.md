# Context

Redscan is built with a black-box perspective in mind, meaning to say from the attacker point of view. This tool is made for discovering exposed assets of a company, asserting the most used informations as well as building a dynamic inventory from vertical and horizontal recon tools, accordingly to a user managed scope.

Redscan was conceived with the idea to automate the recon phase and the vulnerability assertion, as referred to the Bug Bounty Methodology. It was not built to be thought as a standalone automated scan station. It needs human assertion to check what is in the scope, to cross check false positives and also to filter gathered data.

<br/>

# Inspiration

You can find useful resources about similar projects on the following links:

- https://github.com/jhaddix/tbhm
- https://www.youtube.com/watch?v=jHWUkYzMf6k&list=PLUOjNfYgonUtXMr4ljtM9iVUAIPMnD-3Y&index=2
- https://www.youtube.com/watch?v=q11eBk_k6DA&list=PLUOjNfYgonUtXMr4ljtM9iVUAIPMnD-3Y&index=32
- https://www.youtube.com/watch?v=p4JgIu1mceI
- https://pentester.land/cheatsheets/2019/03/25/compilation-of-recon-workflows.html
- https://github.com/BountyMachine
- https://www.hahwul.com/2020/09/23/amass-go-deep-in-the-sea-with-free-apis/

<br/>

# Philosophy

- **Scalable**: Redscan's core is orchestrating every independent worker, thus avoiding bottleneck during data processing.
- **Modular**: Every worker is independent, but all of them are able to communicate with each other via message queues.
- **Fast**: Redscan is conceived with speed in mind, in order to obtain relevant result before other actors.
- **Dynamic**: Add your worker and wait for the next message to come.
- **Eternal**: The tool maintains his own resources to ensure data integrity.
- **Easy to debug**: Nobody is perfect, that is why Redscan logs everything !
- **Data centralization**: All workers publish their results in the same datalake.
- **Monitoring and alerting**: Redscan enables worker and system failures to be detected ASAP, and alerts to be issued in the event of a valuable result found.

<br/>

# Summarized architecture

To better understand the structure of Redscan, here is a diagram showing the interactions between the various components:

![redscan-archi-public](https://github.com/certmichelin/Redscan/assets/1435052/f0ba2d66-9631-4723-8173-642d2e7951ae)

> The division between front-end components and workers in the diagram is only used to better the understanding of the inherent structure of the tool.
