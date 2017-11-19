### Root
    * Provider
       * HashRouter
            * App

### App
    * AuthRoute
        * SplashPage - "/"
    * AuthRoute
        * SessionFormContainer - "/signup"
            * SessionForm
        * SessionFormContainer - "/login"
            * SessionForm
    * ProtectedRoute
        * MainContainer
        * /channels/:id

### SplashPage
    * Header
    * SessionButtonContainer
    * VideoBackdrop
    * Footer

### MainContainer
    * Route: {MainView} - "/channels/:id"
        * MainHeaderContainer
            * ChannelHeader
        * MainChatContainer
            * ChannelMessagesIndex
                * ChannelMessageItem
            * ChannelSideBar (Bonus)
                * ChannelSideBarHeader
                * ChannelSideBarUserIndex
                     * ChannelSideBarUserItem
        * NewMessageForm
    * MainLeftNav
         * HeaderContainer
         * ChannelListContainer
             * ChannelList
                  * ChannelListItem
             * NewChannelForm
         * DirectMessageContainer
             * DirectMessageList
                  * DirectMessageListItem
             * NewDMForm
         * AboutMe



    