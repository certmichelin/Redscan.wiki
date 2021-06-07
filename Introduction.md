# Context

Redscan is built in black box perspective (meaning to say from the attacker point of view) for discovering exposed assets of a company  asserting the most used informations and building a dynamic inventory from vertical and horizontal recon tools accordingly to a user managed scope. 

*Redscan* was conceived by the two main penetration testers of the Michelin Cert with the idea to automatize the recon phase and the vulnerability assertion as referred to the Bug Bounty Methodology. It was not built to be thought as a stand alone automated scan station. It needs human assertion to check what is in the scope, and also to cross check false positive as well as filtering for gathering data.

# inspiration

You can find useful resources about similar projects on the following links:

- https://github.com/jhaddix/tbhm
- https://www.youtube.com/watch?v=jHWUkYzMf6k&list=PLUOjNfYgonUtXMr4ljtM9iVUAIPMnD-3Y&index=2
- https://www.youtube.com/watch?v=q11eBk_k6DA&list=PLUOjNfYgonUtXMr4ljtM9iVUAIPMnD-3Y&index=32
- https://www.youtube.com/watch?v=p4JgIu1mceI
- https://pentester.land/cheatsheets/2019/03/25/compilation-of-recon-workflows.html
- https://github.com/BountyMachine
- https://www.hahwul.com/2020/09/23/amass-go-deep-in-the-sea-with-free-apis/

# Philolosophy

- **Scalability**: Redscan is scalable. That is to say that there is a Core orchestrating every independent worker avoiding bottleneck in process
- **Modular**: Modularity is essential. Every Worker are independent and are communicating via message Queues
- **Fast**: It is fast! It have to stay! Obtains relevant result before other actors
- **Dynamic**: it was meant to be. Add your worker and wait for the next message to come
- **Eternal**: Maintaining his own resources (deleting, backup, export, import...) to be ensure data integrity
- **Debugging**: Nobody is perfect, that is why it log everything
- **Data Centralization**: All workers publish in the same datalake
- **Monitoring/alerting**: Detect worker & system failure asap. Alert analysts as soon as a valuable result is found

# Logical (Business) Architecture

![image](./Resources/R1.png)

# Technical Architecture

![image](./Resources/R2.png)
![image](./Resources/R3.png)