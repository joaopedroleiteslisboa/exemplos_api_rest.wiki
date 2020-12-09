Para uso deste recurso inicie o sistema (API) em seu computador e através de um client HTTP realize requisições À api.

Neste exemplo usaremos o Postman como um client HTTP para desfrutarmos dos recursos exposto pela API.


Com o postman instalado, faça uma requisição GET para o seguinte endereço >> http://localhost:8080/consultas



![Tela Postman](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/Exemplo_Tela_Postman.png)

Em seguida realize um request através do botão SEND para ser retornado todos os valores do Banco de dados conforme ilustração acima


Para fazer uso dos parametros presente na API de consultas dinâmicas, basta informar os seguintes parâmetros de filtros disposto na API cujo são **idConsulta**, **descricao**, **valorConsulta** e **idMedico** .  Estes são os filtros disponíveis para filtrar os registros da tabela de Consultas realizadas por pacientes.

Segue exemplo de passagem dos parâmetros.

![Exemplo paramtros no postman](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/ConsultaPostmanParametros.png) 

Conforme ilustração, foi retornado apenas os dados que corresponde aos valores estipulados nos parâmetros HTTP


Se tratando da implementação no Projeto. Para esse feito de filtros, foi utilizado o Specification JPA, cujo dispõe de alguns recursos do Criteria JPA com Lambdas para sua facilidade no desenvolvimento, acarretando em produtividade. Segue um exemplo de Join da Tabela Consulta para a Tabela Medico.

![exemplo de join de duas tabelas consulta para medico](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/ExemploComnsultaJoinMedico.png)

Conforme podemos observar a linha de código root.join("medico") faz referência a propriedade medico presente na Classe/modelo Consulta.

 ![Classe consulta](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/Classe%20Consulta.png) 

e linha de código cb.equal(join.get("id"), idMedico) faz referência ao campo/propriedade id na classe/Modelo Medico para comparar ao campo parâmetro idMedico recebido na função. 

![Classe medico](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/ClasseMedico.png)

desta forma será possível filtrar dinamicamente os registros das consultas conforme parâmetros recebido na função dos Specifications. Ressalto que em caso de não passar valor para esta função estatica a mesma retorna null é a implementação de lambda não será invocada no retorno. Sendo assim o Specification Jpa entende que não terá uma condição Where na query de consulta com esses parâmetros...  Assim gerando dinamismo nas consultas com os demais campos/funções specifications  possivelmente preenchidos. 


Para invocar este recurso basta adicionar na interface de repositório do Modelo o executo das querys (**JpaSpecificationExecutor**) 

![repositorio](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/InterfaceConsultaRepository.png)

Este será o responsável pela execução dinamica das querys gerada pelo lambda do Specification JPA.

Segue exemplo de como é formada a chamada da implementação apresentada acima na camada de serviço da Api.

![Service](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/ExemploServive.png)


Conforme ilustrado, fazemos uso do recurso org.springframework.data.jpa.domain. **Specification**  e o mesmo espera receber a classe/modelo que desejamos filtrar dentro do seu método de **where** .

E em seguida chamamos as constantes que contem nossa implementação que nesse exemplo é a Classe **ConsultaSpecification ** chamando cada função de filtro com a junção **and **do SQL.


Nesta proxima ilustração seria o **Controller **chamando esse service


![controller](https://github.com/joaopedroleiteslisboa/exemplos_api_rest/blob/feature-querys-specification-examples/screenshot/ExemploConttroller.png)



E assim encerramos esse exemplo de como realizar consultas dinamicas utilizando o Specification JPA. Para melhores informações consulte > https://www.logicbig.com/tutorials/spring-framework/spring-data/combined-specifications.html




