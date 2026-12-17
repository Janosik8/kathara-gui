***An intelligent graphical environment for modeling, configuration automation and verification of network topologies in the Kathara environment***  
   
> **What this document is.** The description under which this thesis was
> registered. It was written by the author, discussed with the supervisor and
> approved by the faculty before the work began, and it defines the work as a
> commission: the scope, the four capabilities and the six expected results.
> It is published here because the thesis cites it, and a reader otherwise has
> no way of checking what was promised against what was delivered. The text is
> reproduced as approved; only the author's student number has been removed.
> Where the thesis calls these six items *goals*, this document calls them
> *expected results* — the wording here is the original.


*Bachelor of Engineering Thesis*  
**Field of study:** Teleinformatics  
**Language:** English  
**Student:** Jan Ogiegło, B.Eng.  

**Scope:**

Developing network topologies for educational classes and laboratory experiments in the Kathara environment is currently a highly manual, tedious, and time-consuming process. This manual approach distracts from the core purpose of using the platform, which is to configure routing protocols and study network behavior. Instead of focusing on fundamental networking concepts, users are often forced to manage the intricacies of environment-specific files, such as `lab.conf`. Consequently, manually editing these configuration files every time an exam scenario is created, modified, or fixed significantly burdens instructors and creates an artificial barrier for students trying to translate their concepts into a functioning network. The aim of this thesis is to create a custom application that automates repetitive tasks and relieves the user of the burden of file management. The application will not replace the designer in generating ideas, but will serve as a supporting tool to seamlessly translate a concept into a ready-to-use scenario.

The application will offer users four main capabilities. First, it will enable the specification of network topologies and addressing plans using an interactive graphical editor, which will significantly reduce the design process time. Second, it will provide immediate translation of the graphical representation into native Kathara configuration files, supporting deployment and convenient scenario management. Third, it will provide mechanisms for initial verification and test deployment to ensure that the baseline infrastructure operates correctly. Fourth, the application will automate the retrieval of the current configuration from all running devices, eliminating the need to manually log into individual containers to copy files. This will allow for instant exporting and saving of the entire laboratory's state, facilitating the subsequent resumption of work or the transfer of the environment to another computer.

Special emphasis during the system design will be placed on usability considerations. The priority is to create a reliable and refined tool with an interface fully adapted to accessibility best practices.

**Expected results:**

As a result of this thesis, a refined application will be developed, offering:

●  	A graphical network topology editor for the visual specification of nodes and connections.  
●  	A configurator assisting the user in defining and verifying the addressing plan.  
●  	A configuration file generator supporting direct deployment to the Kathara environment.  
●  	A configuration retrieval mechanism from the running containers of the virtual environment.  
●  	A module for simple management of educational scenarios, including their saving and loading.  
●  	An accessible graphical user interface that incorporates accessibility standards.