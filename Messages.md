# Messages

For create a new network message you need write a next code:

    public class TestNetMessage: BaseNetworkMessage {
        public TestNetMessage(int actionId) : base(actionId) {}
        
        [NetMember]
        public string ForMessage { get; set; }
        
        public short IgnoreForMessages { get; set; }
    }

Class property with name `ForMessage` can be serialized and deserialized for network streaming, because this property has attribute `NetMemberAttribute`. This attribute mark all required fields for network streaming. In future this attribute wiil have many attributes for more flexiablity.

After this you must register you actionId with this message type. For usability use common code space for server and client side, for example create external project with message registrators.

    public static class MessageActionsConfiguration
    {
        public const int TestActionId = CoreMessageActionIds.CustomActionId + 0;

        public static void RegisterMessageTypes(IActionMessageTypeRegistrator registrator)
        {
            registrator.RegisterActionMessageType<TestNetMessage>(TestActionId);
        }
    }

If your message designed for specific action you can override constructor for your message, for example:

    public class TestNetMessage: BaseNetworkMessage {
        public TestNetMessage() : base(MessageActionsConfiguration.TestActionId) {}
        
        [NetMember]
        public string ForMessage { get; set; }
        
        public short IgnoreForMessages { get; set; }
    }

