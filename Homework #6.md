Все параметры сервера вынести в ресурсы, даже если эти параметры не изменны:

1. Создать интерфейс 'Resource' и класс 'GameSessionResource', в котором хранить все переменные, необходимые для создания игровой сессии.
1. Создать класс 'ResourceFactory', который можно сделать либо Singleton, либо Context. Получать ресурс можно следующим образом:

    GameSessionResource resource = (GameSessionResource) ResourceFactory.instance().get("./GameResource.xml");