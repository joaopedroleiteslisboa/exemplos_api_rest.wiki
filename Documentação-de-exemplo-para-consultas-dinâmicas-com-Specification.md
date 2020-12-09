Para uso deste recurso inicie o sistema (API) em seu computador e através de um client HTTP realize requisições À api.

Neste exemplo usaremos o Postman como um client HTTP para desfrutarmos dos recursos exposto pela API.


Com o postman instalado, faça uma requisição GET para o seguinte endereço >> http://localhost:8080/consultas



![Tela Postman](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/Exemplo_Tela_Postman.png)

Em seguida realize um request através do botão SEND para ser retornado todos os valores do Banco de dados conforme ilustração acima


Para fazer uso dos parametros presente na API de consultas dinâmicas, basta informar os seguintes parâmetros de filtros disposto na API cujo são **idConsulta**, **descricao**, **valorConsulta** e **idMedico** .  Estes são os filtros disponíveis para filtrar os registros da tabela de Consultas realizadas por pacientes.

Segue exemplo de passagem dos parâmetros.

![Exemplo paramtros no postman](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/ConsultaPostmanParametros.png) 

Conforme ilustração, foi retornado apenas os dados que corresponde aos valores estipulados nos parâmetros HTTP