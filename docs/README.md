# ACRE

<h2>Introduction</h2>

<p>ACRE (Agent Conversation Reasoning Engine) is a project designed to furnish agent platforms (and, by extension, the agents themselves) with the facilities necessary for reasoning about conversations. As messages are sent and received, ACRE will match these to conversations (following pre-defined protocols) and generate appropriate beliefs that will allow the developer to manage communication more easily.</p>

<p>To date, ACRE has been integrated with the Agent Factory framework and the <a href="http://www.astralanguage.com">ASTRA agent programming language</a>.</p>

<h2>Downloads</h2>
<a href="acre_downloads.md">Downloads</a>

<h3>Usage</h3>
<ul>
<li><a href="af_acre.md">Using ACRE in Agent Factory</a></li>
<li><a href="repository-manager.md">Using the Repository Manager</a></li>
<li><a href="acre-conversations.md">How ACRE Conversations Work</a></li>
</ul>

<h3>Components</h3>
<p>The Agent Factory implementation of ACRE consists a number of different components, which are outlined below. These pages include discussion of the actions and percepts made available by ACRE to help with the handling of communication.
<ul>
   <li>The <a href="acre_module.md">ACRE Module</a> is the core component to be imported into ACRE-enabled agents. It manages individual conversations.</li>
   <li>The <a href="acre_group_module.md">ACRE Group Module</a> allows an agent to handle multiple related conversations together.</li>
   <li>The <a href="protocol_manager.md">Protocol Manager</a> is a platform service allowing protocol definitions to be loaded for the use of all agents</li>
</ul>
</p>

<h3>Resources</h3>
<ul>
   <li><a href="https://github.com/ishnid/MAS-ACRE/blob/master/src/is/lill/acre/xml/protocol.xsd">XML Schema Definition for protocol definitions</a></li>
   <li><a href="https://github.com/ishnid/MAS-ACRE/blob/master/src/is/lill/acre/xml/repository.xsd">XML Schema Definition for ACRE protocol repositories</a></li>
</ul>

The example protocol repositories are included in the [examples](../examples/) and [trading](../trading/) folders.
