# ACRE Module

<p>The ACRE Module supplies a number of actions that are available to agents for the management of conversations and protocols. These are outlined below. Each conversation is identified by a unique identifier (generated either by the module or by the other participating agent), which is referred to as <tt>?cid</tt> in the following actions. Protocols also have a unique identifier (created by the protocol's author), which is referred to as <tt>?pid</tt>.
</p><p>For details on how to get started using the ACRE Module, please refer to the <a href="af_acre.md" title="ACRE User Guide">ACRE User Guide</a>.
</p>

<h4>Setup</h4>

<p>Before you can use any of the actions below, it is necessary to load the module into your agent. The class to load is <tt>is.lill.acre.agent.module.ACREModule</tt>.
</p>

<dl><dt> <code>addRepository(?url)</code>&nbsp;</dt><dd> This action is used to specify a protocol repository to be used. The <tt>?url</tt> parameter specifies the location of the base of the repository. At present, this supports URLs beginning with <tt>http://</tt> or <tt>file://</tt>.
</dd><dt> <code>init</code>&nbsp;</dt><dd> Initialise the ACRE module. This must be called by any ACRE-enabled agent and will result in the ACRE module binding itself to the Protocol Management Service, in order to fetch details of any repositories previously added using the <tt>addRepository</tt> action. On completion of the initialisation process, the belief <tt>ready(acre)</tt> is adopted for one iteration, and this can then be used to trigger the start of any communication with other agents.
</dd></dl>

<h4>Managing Contacts</h4>

<p>The ACRE Module includes an internal address book. Any agent added as a contact to the address book may be referred to only by its name when saving messages. Thus, programmers need not be concerned with managing the addresses of agents once they have been added as contacts.
</p>

<dl><dt> <code>addContact(?aid)</code>&nbsp;</dt><dd> Add a contact to the address book. The <tt>?aid</tt> parameter should be an agent identifier in the form: <tt>agentID(<i>name</i>,addresses(<i>address1</i>[,<i>address2</i>...]))</tt>. Once added to the address book, an agent may be referred to solely by its name, with the ACRE module finding the appropriate address from the address book (according to FIPA standards, agent names should be unique).

<p>Alternatively, the <tt>?aid</tt> can just be the name of the agent. ACRE will default to a local address on the same agent platform.</p>
</dd><dt> <code>removeContact(?aid)</code>&nbsp;</dt><dd> Remove an agent from the contact list. Here, the <tt>?aid</tt> parameter can either be the same format as for the <tt>addContact</tt> action (though it is only the name of the agent that is used to identify it) or just the agent's name..
</dd></dl>

<h4>Sending Messages</h4>

<dl><dt> <code>start(?pid,?receiver)</code>&nbsp;</dt><dd> Begin a new conversation, without sending any messages. The conversation begins in its start state, and the <tt>start</tt> action must be subsequently called in order to send messages as part of this conversation. The <tt>?pid</tt> parameter identifies the protocol that the conversation is to follow, whereas <tt>?receiver</tt> identifies the agent that is to be the other participant in the conversation.
</dd><dt> <code>start(?pid,?receiver,?performative,?content)</code></dt><dd> Begin a new conversation and send the first message. The <tt>?pid</tt> and <tt>?receiver</tt> operate in the same way as the 2-parameter <tt>start</tt> action. The <tt>?performative</tt> and <tt>?content</tt> parameters refer to the details of the initial message that is to be sent. These are used in the same way as in the <tt>advance</tt> action, below.
</dd><dt> <code>start(?pid,?receiver,?performative)</code></dt><dd> Identical to the 4-parameter version of <code>start</code> except that the message is sent with an empty <code>content</code> field.
</dd><dt> <code>advance(?cid,?performative,?content)</code>&nbsp;</dt><dd> Send a message as part of an existing conversation (identified by <tt>?cid</tt>). If <tt>?cid</tt> is a list, then all the conversations whose identifiers are included in the list will be advanced using the same message details. The performative and content associated with the message are set in the <tt>?performative</tt> and <tt>?content</tt> parameters, respectively. If these do not match an active transition, an <tt>unmatchedMessage(?performative,?sender,?content)</tt> event will be raised by the ACRE Module.
</dd><dt> <code>advance(?cid,?performative)</code></dt><dd> Identical to the 3-parameter version of <code>advance</code> except that the message is sent with an empty <code>content</code> field.
</dd></dl>

<h4>Managing Conversations</h4>

<dl><dt> <code>forget(?cid)</code>&nbsp;</dt><dd> Remove the conversation identified by <tt>?cid</tt> from the agent's memory. Although possible for any conversation, it is recommended that this be used only for conversations that have been finished or failed. All details of the conversation will be permanently forgotten.
</dd><dt> <code>archive(?cid)</code>&nbsp;</dt><dd> Archive a conversation. When archived, beliefs will not be generated by the knowledge sensor for the conversation (other than a <code>conversationArchived</code> belief). This presents finished conversations polluting the belief base. Suitable for situations where it is not currently necessary to reason about the conversation but it is not desirable to forget its details entirely.
</dd><dt> <code>recall(?cid)</code>&nbsp;</dt><dd> Reverses the archiving of a conversation, restoring it to the belief base of the agent.
</dd><dt> <code>setTimeout(?cid,?timeout)</code>&nbsp;</dt><dd> Set a timeout for the conversation identified by <tt>?cid</tt>. This is expressed in milliseconds in the <tt>?timeout</tt> parameter. Outgoing messages will have an appropriate <tt>reply-by</tt> parameter set, and whenever a conversation is not advanced within the specified time, a <tt>conversationTimeout(?cid)</tt> event is raised to make the agent aware of this.
</dd><dt> <code>annotate(?cid,?annotation)</code>&nbsp;</dt><dd> Add an annotation to a conversation (e.g. to add some piece of additional information about the subject of the conversation). Annotations added in this way will persist until the conversation is removed from memory using the <code>forget(?cid)</code> action or until the annotation is removed using one of the <code>deannotate</code> actions.
</dd><dt> <code>deannotate(?cid)</code>&nbsp;</dt><dd> Remove all annotations from a conversation.
</dd><dt> <code>deannotate(?cid,?annotation)</code>&nbsp;</dt><dd> Remove a specified annotation from a conversation.
</dd></dl>

<h4>Cancelling</h4>

<dl><dt> <code>cancel(?cid)</code>&nbsp;</dt><dd> Initiate a <tt>cancel</tt> meta-protocol to cancel the conversation identified by <tt>?cid</tt>
</dd><dt> <code>confirmCancel(?cid)</code>&nbsp;</dt><dd> Continue a <tt>cancel</tt> meta-protocol by agreeing to cancel the conversation identified by <tt>?cid</tt>. This should only be called when a <tt>conversationCancelRequest(?cid)</tt> event has been raised to indicate that the other participant in the conversation has requested that it be cancelled. Otherwise, this action will have no effect.
</dd><dt> <code>denyCancel(?cid)</code>&nbsp;</dt><dd> After receiving a request to cancel a conversation (indicated by the <tt>conversationCancelRequest</tt> event), this action will prevent the parent conversation (identified by <tt>?cid</tt> from being cancelled.
</dd></dl>

<h3>Event Percepts</h3>

<p>Event Percepts are created by the event sensor: a component of the ACRE module that causes an agent to gain beliefs about one-off occurrences. Please note that if you are using the AF-AgentSpeak AOP language, only events that are handled by your program are visible in the debugger.
</p>
<dl><dt> <code>ready(acre)</code>&nbsp;</dt><dd> This indicates that the ACRE module has been successfully loaded and has bound itself to the Protocol Manager Service.
</dd><dt> <code>notBoundToACREService</code>&nbsp;</dt><dd> This event indicates that the ACRE module may not yet be used as it has not bound to the platform service that it requires to gain access to protocol definitions.
</dd><dt> <code>conversationAdvanced(?cid,?state,?length)</code>&nbsp;</dt><dd> The conversation identified by <tt>?cid</tt> advanced as a result of a message being sent or received. The current state of the conversation is now <tt>?state</tt> (which will be the name of a state included in the protocol definition). The <tt>?length</tt> parameter indicates the number of message that have been exchanged as part of this conversation.
</dd><dt> <code>conversationStarted(?cid)</code>&nbsp;</dt><dd> A new conversation identified by <tt>?cid</tt> has been created.
</dd><dt> <code>conversationEnded(?cid)</code>&nbsp;</dt><dd> The conversation identified by <tt>?cid</tt> has reached a final state and is now finished.
</dd><dt> <code>conversationFailed(?cid)</code>&nbsp;</dt><dd> The conversation identified by <tt>?cid</tt> has failed. This occurs when a message is sent or received states that is is part of the specified conversation but is not capable of triggering a transition from its current state.
</dd><dt> <code>conversationCancelRequest(?cid)</code>&nbsp;</dt><dd> A request has been received from the other participant in the conversation identified by <tt>?cid</tt> to cancel the conversation.
</dd><dt> <code>conversationCancelConfirmed(?cid)</code>&nbsp;</dt><dd> The other participant in the conversation has agreed to cancel the conversation identified by <tt>?cid</tt>.
</dd><dt> <code>conversationCancelFailed(?cid)</code>&nbsp;</dt><dd> The other participant in the conversation has declined to cancel the conversation identified by <tt>?cid</tt> after it has been requested.
</dd><dt> <code>conversationTimeout(?cid)</code>&nbsp;</dt><dd> The conversation identified by <tt>?cid</tt> has timed out. This occurs when a timeout time has previously been set using the <tt>acre.timeout(?cid,?time)</tt> action and a response has not been received within the specified timeframe.
</dd><dt> <code>conversationMessage(?cid,?perf,?content)</code>&nbsp;</dt><dd> Details of a message that advanced a conversation (only arises alongside a <code>conversationAdvanced</code> event). The <code>?perf</code> parameter is the performative of the message and <code>?content</code> is the message content.
</dd><dt> <code>unmatchedMessage(?performative,?sender,?content)</code>&nbsp;</dt><dd> A problem occurred when attempting to associate a message with a conversation. This event is triggered whenever a message cannot be matched to an active conversation and is incapable of starting a conversation that follows a known protocol.
</dd><dt> <code>ambiguousMessage(?performative,?sender,?content)</code>&nbsp;</dt><dd> A problem occurred when attempting to associate a message with a conversation. This event is triggered whenever a message is capable of advancing multiple active conversations or starting new conversations following known protocols.
</dd></dl>

<h3>Knowledge Percepts</h3>

<p>Knowledge percepts are created by the Knowledge Sensor. These are ongoing beliefs about the progress of conversations, and are available to the agent at all times during the lifetime of a conversation to aid reasoning about conversations.
</p>

<dl>
<dt> <code>conversationArchived(?cid,?pid,?aid)</code>&nbsp;</dt><dd> The conversation identified by <tt>?cid</tt> has been archived. The <tt>?pid</tt> holds the identifier of the protocol that the conversation followed, whereas the <tt>?aid</tt> is the identifier of the other agent that was involved in the conversation.
</dd>

<dt> <code>conversationStatus(?cid,?status)</code>&nbsp;</dt><dd> This indicates the status of the conversation identified by <tt>?cid</tt>. The <tt>?status</tt> of a conversation may be one of the following list: ACTIVE, FAILED, FINISHED, STALE, READY, CANCELLING, CANCELLED.
</dd>

<dt> <code>conversationParticipant(?cid,?aid)</code>&nbsp;</dt><dd> This indicates that the other agent participating in the conversation identified by <tt>?cid</tt> has the unique identifier <tt>?aid</tt>.
</dd>

<dt> <code>conversationProtocolID(?cid,?pid)</code>&nbsp;</dt><dd> This indicates that the unique identifier of a the protocol a conversation is following. The conversation is identified by <tt>?cid</tt> and the protocol has the identifier <tt>?pid</tt>.
</dd>

<dt> <code>conversationProtocolName(?cid,?pname)</code>&nbsp;</dt><dd> The unique identifier of protocols consists of three distinct parts: the name, the namespace and the version of the protocol. It is sometimes preferable to deal with only portions of this identifier at a time. Thus, this belief indicates only the `name' portion of the protocol identifier (<tt>?pname</tt>).
</dd>

<dt> <code>conversationProtocolNamespace(?cid,?pnamespace)</code>&nbsp;</dt><dd> This indicates only the `namespace' portion of the protocol's unique identifier (<tt>?pnamespace</tt>).
</dd>

<dt> <code>conversationProtocolVersion(?cid,?pversion)</code>&nbsp;</dt><dd> This indicates the version of the protocol the conversation is following (<tt>?pversion</tt>).
</dd>

<dt> <code>conversationState(?cid,?state)</code>&nbsp;</dt><dd> An active conversation is always in some named state (state names are specified in the protocol definition). This indicates that the conversation identified by <tt>?cid</tt> is currently in the state named in the <tt>?state</tt> parameter.
</dd>

<dt> <code>conversationLength(?cid,?length)</code>&nbsp;</dt><dd> This contains the number of messages that have been exchanged as part of the conversation thus far. The <tt>?cid</tt> parameter again specifies the unique conversation identifier, with <tt>?length</tt> being the number of messages.
</dd>

<dt> <code>knownProtocol(?pid)</code>&nbsp;</dt><dd> Indicates that a protocol with the unique identifier <tt>?pid</tt> is known to the Protocol Manager and can be used by the agent.
</dd>

<dt> <code>annotation(?cid,?annotation)</code>&nbsp;</dt><dd> A belief to record an annotation that was added to a conversation earlier (using the <code>annotate(?cid,?annotation)</code> action).
</dd>

<dt> <code>conversationHistory(?cid,?index,?type,?perf,?content)</code>&nbsp;</dt><dd> Details about a message that was sent as part of the conversation identified by <code>?cid</code>. The <code>?index</code> parameter indicates where the message came in the conversation (1 for the first message, 2 for the second, etc.). The <code>?type</code> parameter will be <i>sent</i> if this agent sent the message, or <i>received</i> if the message was sent by the other participant in the conversation. The <code>?perf</code> and <code>?content</code> parameters relate to the details of the message itself.
</dd>

</dl>
