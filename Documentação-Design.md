## Bem vindo a documentação da API ESG Score!

Nessa documentação iremos explicar os módulos desenvolvidos no nosso projeto, como eles serão utilizados e por que foram criados.

A nossa POC contém 3 módulos:
  1. Core
  2. Classifier
  3. Scorer

O módulo core é o nosso orquestrador, sua responsabilidade é de processar eventos e envia-los para os módulos responsáveis pela sua tratativa.

Classifier é o nosso módulo classificador, devido a grande forma de se obter dados pela plataforma open finance, criamos um módulo para filtrar e classificar os dados recebidos em relação a sua área de impacto (meio ambiente, transporte, saúde, etc).

Scorer é o módulo responsável por aplicar modelos matemáticos especializados por contexto (transporte, energia, etc) sobre eventos previamente classificados relevantes para cada indicador.

### Desenho da arquitetura utilizada na PoC
![esg_score_as_is.drawio.png](https://github.com/Novatics/esg-score-api/blob/main/esg_score_as_is.drawio.png)