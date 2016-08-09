The FaceBot framework architecture is based on Events (Facebook's Messenger Platform callbacks) and AutoReplies (developer-defined replies to that event).

Each Event implements the EventCallbackHandler interface. This interface contains two methods:

    public interface EventCallbackHandler {

	/**
	 * A method which evaluates whether the callback should be processed by this
	 * handler.
	 * 
	 * @param envelope
	 *            the callback message
	 * @return true if the callback should be processed by this handler,
	 *         otherwise false
	 */
	public boolean verifyEventCondition(MessageEnvelope envelope);

	/**
	 * A method that defines how to handle this callback.
	 * 
	 * @param envelope
	 *            the callback message
	 */
	public void handleCallback(MessageEnvelope envelope);

    }

The verifyEventCondition defines <i>when</i> the Event should be handled, while the handleCallback defines <i>how</i> the Event should be handled.



