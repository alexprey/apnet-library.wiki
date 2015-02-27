# Routing and Controllers

You can create a message controller with message routing. This method change your point of view for all network application. Say NO for Switch-Case construction, use controllers and routing!

    public class ServerChatController : BaseMessageController
    {
        [MessageActionHandler(MessageActionsConfiguration.PlayerChatActionId)]
        public void ChatMessage(PlayerChatMessage message)
        {
            if (message != null)
            {
                Console.WriteLine("Chat[{0}]: {1}", message.PlayerId, message.Message);
            }
        }
    }

Use `MessageActionHandlerAttribute` attribute on methods in BaseMessageController class. In controller you can handle some network actions. Also you can handle exceptions in your controllers. For this you should override `OnException` method in your controller.