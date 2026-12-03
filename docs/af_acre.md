# ACRE User Guide

<h2>Introduction</h2>
<p>This page serves as an introduction to incorporating ACRE into Agent Factory, by enabling agents to reason about conversations in which they are engaged. The language used in the examples is AF-AgentSpeak, although any language that has been integrated into the Common Language Framework should work in a similar fashion.</p>

<h3>Download/Install</h3>
<p>To use ACRE, you will need:
   <ul>
      <li>The two ACRE JAR files: MAS-ACRE and AF-ACRE (in your classpath).</li>
      <li>If you wish to see protocol visualisations, you will need the <code>dot</code> utility from <a href="http://www.graphviz.org/">Graphviz</a>, which must be in your path.</li>
   </ul>
</p>

<h3>Setup</h3>
<p>After downloading and installing the components above, in order to keep track of the protocols to be used by the ACRE-enabled agents, you must first load the ACRE Protocol Manager Platform Service in your run configuration.</p>

<p>The following Debug Configuration is adapted from the AF-AgentSpeak user guide. The additional lines necessary to load the ACRE Protocol Manager Platform Service and its debugger addon are highlighted in bold:

<pre class="code">
<b>import is.lill.acre.debugger.ProtocolManagerServiceInspectorFactory;</b>
<b>import is.lill.acre.service.ProtocolManagerPlatformService;</b>
import com.agentfactory.agentspeak.interpreter.AgentSpeakArchitectureFactory;
import com.agentfactory.agentspeak.debugger.AgentSpeakStateManagerFactory;
import com.agentfactory.agentspeak.debugger.inspector.AgentSpeakInspectorFactory;
import com.agentfactory.visualiser.DebuggerRunConfiguration;

public class HelloDebugConfiguration extends DebuggerRunConfiguration {
   public String getName() {
       return "helloworld";
   }

   public String getDomain() {
       return "ucd.ie";
   }

   public void configure() {
       <b>addServiceInspectorFactory( new ProtocolManagerServiceInspectorFactory() );</b>
       addLanguageSupport(new AgentSpeakInspectorFactory(), new AgentSpeakStateManagerFactory());
       super.configure();
       addArchitectureFactory(new AgentSpeakArchitectureFactory());
       <b>addPlatformService( ProtocolManagerPlatformService.class, ProtocolManagerPlatformService.NAME );</b>

       addAgent("Bob", "helloworld.aspeak");
   }

   public static void main(String[] args) {
       new HelloDebugConfiguration().configure();
   }
}
</pre>
</p>

<p>The first of these lines is to allow integration of the Protocol Manager into the debugger. When the Agent Factory Debugger is launched, an additional entry is present under the <em>Platform Services</em> section of the left-hand side-pane. The tabs in that debugger panel allow you to see the agents that are bound to the platform service, and also the protocols that have been loaded. Double-clicking on the name of a protocol will result in a diagram being generated in the main section of the screen (requires Graphviz: see above). The debugger is shown in the following screenshot:</p>

<img src="images/ProtocolManagerDebugger.png" />

<p>The second additional line in the Debug Configuration loads the Protocol Manager Platform Service itself. Without this, none of the agents will have access to ACRE protocols and the advantages of using ACRE are lost.</p>

<p>If it is desired to make the Protocol Manager aware of a protocol repository on startup, the above line to add the Platform Service may be replaced with:
<pre class="code">
Properties prop = new Properties();
prop.put( "repository", "http://acre.lill.is/examples" );
addPlatformService( ProtocolManagerPlatformService.class, ProtocolManagerPlatformService.NAME, prop );
</pre>
</p>

<h3>Writing Agents</h3>

<h4>Loading the ACRE Module</h4>

<p>When writing an ACRE-enabled agent, the first requirement is that the <a href="acre_module.md">ACRE Module</a> be loaded. This serves as the <a href="acre_agent_interface.md">interface between the agent and the ACRE components</a>. It exposes a number of actions to the agent that facilitate easier communication, along with providing information (by way of appropriate beliefs) about the status of ongoing conversations and loaded protocols.</p>

<p>The module is loaded by adding the following line of code to your agent:</p>

<pre class="code">module acre -> is.lill.acre.agent.module.ACREModule;</pre>

<p>When the module is loaded, it is necessary to initialise it using the <code>init</code> action. This causes the module to connect to the Protocol Manager Platform Service, so that protocol definitions can be accessed. Once this has occurred, the belief <code>ready(acre)</code> is adopted to indicate this.</p>

<p>In order to be able to engage in conversations, it is necessary to load some protocols from a protocol repository. This is done by means of the <code>addRepository</code> action. It is generally a good idea to do this before calling the <code>init</code> action. This way, the repository URL is supplied to the module before it connects to the Protocol Manager. When this connection is made, the repository is loaded immediately, meaning that when the <code>ready(acre)</code> belief is adopted, your agent is fully ready to engage in conversations.</p>

<p>It is important to note that each ACRE-enabled agent has access to all protocols that have been loaded by the Protocol Manager. For this reason, it is not necessary for every agent to add the same protocol repository when it connects to the platform service.</p>

<p>A typical commitment rule to initialise the ACRE module is as follows. This is triggered on the first iteration of the agent, when the <code>initialised</code> event is automatically triggered (this is a core feature of AF-AgentSpeak and is not ACRE-specific).</p>

<pre class="code">+initialized : true <-
   acre.addRepository("http://acre.lill.is"),
   acre.init;
</pre>

<h4>Starting Conversations</h4>

<p>A conversation may be initiated using the <code>start</code> action. This action requires four parameters, as follows:</p>

<ul>
   <li>The <em>Protocol Identifier</em> is used to uniquely identify the protocol that the conversation is to follow. Generally, this follows the pattern namespace_name_version. However, for convenience, in smaller systems the name alone can be provided, where it is known that there will not be two protocols with the same name.</li>
   <li>The <em>Participating Agent</em> is the identifier of the agent with which you wish to converse. If this has previously been added to the address book, then just the name of the agent is required. If not, a full agent identifier must be provided, in the form <code>agentID(name,addresses(address1[,address2...]))</code></li>
   <li>The <em>performative</em> of the first message to be sent as part of this conversation.</li>
   <li>The <em>content</em> of the first message to be sent as part of the conversation.</li>
</ul>

<p>The <code>start</code> action will return the automatically-generated conversation identifier, so that the conversation may be recorded, reasoned about and referred to later.</p>

<p>As an example, assume that the first task to be carried out is to initiate a conversation with an agent named <code>John</code>. This conversation should begin a Vickrey Auction using a protocol named <code>vickreyauction</code>. The following rule may be used for this purpose:</p>

<pre class="code">
+ready(acre) : true <-
   acre.addContact(agentID(John,addresses("local:localhost"))),
   ?cid = acre.start(vickreyauction,John,cfp,bidFor(painting)),
   .println( ?cid );
</pre>

<h4>Responding to Conversations</h4>

<p>Sending a message as part of an active conversation is done by using the advance action. With active conversations, the ACRE Module has recorded the details of the other agent involved in the conversation, regardless of which agent began it.</p>

<p>The advance action requires three parameters:</p>

<ul>
   <li>The unique identifier of the conversation you wish to advance (this will typically be acquired by using a commitment rule).</li>
   <li>The performative of the message to be sent.</li>
   <li>The content of the message to be sent.</li>
</ul>

<p>The following is an example of a commitment rule that would be used to advance a conversation:</p>

<pre class="code">
+conversationAdvanced(?cid,awaiting_bid,?length) : true <-
   acre.advance(?cid,propose,bid(painting,200));
</pre>

<p>This rule is triggered by a <code>conversationAdvanced</code> <a href="acre_module.md">event</a>, which indicates that the state of the conversation has been changed by the sending or receipt of a message. This belief includes the name of the state that the conversation has been advanced to, as well as the current length of the conversation (i.e. the number of messages that have been exchanged as part of the conversation).</p>

<p>For AF-AgentSpeak agents, it strongly advised to use ACRE events as triggers for commitment rules. Using knowledge percepts as triggers may result in a situation where no event is triggered by AF-AgentSpeak, as the agent's belief base has not changed since the last iteration.</p>

<h4>Cancelling Conversations</h4>

<p>Either agent involved in a conversation may ask for it to be cancelled at any time. However, the conversation is not considered to be cancelled unless both participants agree. The cancellation process is initiated by using the cancel action, as illustrated below:</p>

<pre class="code">
+wantToCancel(?cid) : true <-
   acre.cancel(?cid);
</pre>

<p>For an agent that receives a request to cancel a conversation, it may reply either by confirming the cancellation (using the <code>confirmCancel</code> action) or by denying the request (using <code>denyCancel</code>). The cancellation request itself is indicated by a <code>conversationCancelRequest</code> event being triggered. This is illustrated below:</p>

<pre class="code">
+conversationCancelRequest(?cid) : true <-
   acre.confirmCancel(?cid);
</pre>

<pre class="code">
+conversationCancelRequest(?cid) : true <-
   acre.denyCancel(?cid);
</pre>
   
<p>Depending on whether the cancellation is agreed to or not, the agent that initiated the cancellation will have either a <code>conversationCancelConfirmed</code> or <code>conversationCancelFailed</code> event, so that it can take appropriate action in either case.</p>

<h3>Debugging</h3>
<p>ACRE makes it far easier for developers to observe the communication their agents are involved in. A Conversations tab is loaded into the Agent Factory debugger any time the ACRE Module is deployed in an agent. This allows you to filter ongoing conversations by the participating agent or by the underlying protocol.
 </p>
 
 <img src="images/Conversation-debugger.png" />
