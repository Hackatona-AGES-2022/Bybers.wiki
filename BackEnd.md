# Tecnologias
Utilizamos NodeJs para a criação de nossa API.


# Bibliotecas
* Nodemon  --> Para agilizar o desenvolvimento, já que atualiza o servidor automaticamente ao salvar.
* Express  --> Fornece recursos para construção de servidores web.
* Mongoose --> Auxilia na integração com o banco de dados, que é MongoDB.

# Rotas de Backend
Utilizamos modelo de controladores para manejar as rotas e acesso as entidades do banco de dados.

Nossas rotas:
*** usersControllers**
- POST api/user/create
    
Criação de um novo usuário.
- GET api/user/getOne/:id
    Busca de um usuári específico pelo seu identificador.
- PATCH api/user/update/:id
    Atualização das inforações de um usuário a partir do seu identificador.
- DELETE api/user/delete/:id
    Exclusão de um usuário a partir do seu identificador.

*** userDayController**
- POST api/user-day/create
    Criação e inicialização de um dia relacionado ao usuário pelo seu identificador
- GET api/user-day/getNext7Days/:user_id
    Busca dos ultimos sete dias cadastrados pelo usuário.
- GET api/user-day/getOne/:id
    Busca de um dia específico pelo identificador do usuário para uma data específica.

*** activityController**
- GET api/activities/getAllActivitiesByDay/:user_id
    Busca de todas as atividades cadastradas para um dia específico, mapeada pelo usuário e o dia em questão.
- POST api/activities/create/:user_id
    Cadastro de uma nova atividade, a partir de um usuário e de qual dia é aquela atividade. Nesse serviço, caso o dia ainda não esteja criado para aquele usuário, irá iniciá-lo; caso contrário, irá adicionar na lista de atividades daquele dia.
    