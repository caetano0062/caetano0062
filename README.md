<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Felipe Caetano, Trabalho com sistemas WMS, PostgreSQL, IA generativa e AWS">
</picture>

Trabalho com sistemas de gestão de armazém na **Kaizen Solutions**, em Goiânia: investigo problemas no código e no PostgreSQL e proponho melhorias de processo. Estou levando minha carreira para a Inteligência Artificial.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sql-dark.svg">
  <img src="assets/sql-light.svg" width="100%" alt="Cargo: Analista de Sistemas WMS. Empresa: Kaizen Solutions. Formação: Engenharia de Software, 7º período. Foco: IA generativa na AWS. Prêmio: Top 50 da Jornada Tech AWS 2026.">
</picture>

- Entre os **50 melhores premiados** da Jornada Tech AWS, imersão em IA generativa do Santander Open Academy (2026)
- Estudando para a certificação **AWS Certified AI Practitioner** (AIF-C01)

## Experiência

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/carreira-dark.svg">
  <img src="assets/carreira-light.svg" width="100%" alt="Linha do tempo: Metacom de 2021 a 2023, Fortbras de 2024 a 2025, Kaizen desde novembro de 2025, Jornada AWS em 2026.">
</picture>

Clique em um cargo para ver o que fiz nele.

<details>
<summary><b>Analista de Sistemas WMS</b>, Kaizen Solutions <sub>(nov 2025 até hoje)</sub></summary>
<br>
<p>Quando um cliente relata um problema, investigo no banco e no código. Resolvo o que está ao meu alcance e, quando o sistema precisa mudar, escrevo o ticket para o desenvolvimento com cenário, evidências e causa provável.</p>
<p><b>Tickets que abri</b></p>
<table>
<tr><th align="left" width="50%">Problema</th><th align="left" width="50%">O que eu fiz</th></tr>
<tr><td valign="top">Pedidos constavam como enviados ao ERP sem o ERP ter concluído, e isso bloqueava o faturamento.</td><td valign="top">Rastreei a causa provável: o pedido era marcado como enviado antes da confirmação do ERP.</td></tr>
<tr><td valign="top">Peso e volume absurdos vindos do ERP estouravam um campo do banco e paravam a tela de expedição.</td><td valign="top">Encontrei o estouro, propus limites para os valores e ativei um trigger no PostgreSQL até a correção definitiva.</td></tr>
<tr><td valign="top">Uma carga inteira ficava sem mapa de separação por causa de estoque vencido, sem nenhum aviso.</td><td valign="top">Propus um parâmetro opcional e uma mensagem de erro clara.</td></tr>
<tr><td valign="top">Ao cancelar um armazenamento, o estoque sumia do endereço no sistema, mas a mercadoria continuava lá.</td><td valign="top">Propus gerar uma ordem de movimentação de retorno.</td></tr>
<tr><td valign="top">O endereçamento de crossdocking falhava quando a identificação de um palete era reaproveitada.</td><td valign="top">Reproduzi o erro e gravei um vídeo como evidência.</td></tr>
</table>
<p><b>O que resolvi direto</b></p>
<ul>
<li>Relatórios em SQL sob medida: recebimento, controle de lote, cortes, reposição e ocupação de paletes</li>
<li>Consultas de integração com o ERP, para trazer só produtos de revenda e sem itens de nota repetidos</li>
<li>Chegada de pedidos que parava de tempos em tempos, estabilizada com reinício automático</li>
</ul>
<p><b>Melhorias que propus</b></p>
<ul>
<li>Exportação para Excel e ordenação de colunas no gerador de relatórios</li>
<li>Aviso de erro com link direto para a tela de correção</li>
<li>Registro de quem desligou um serviço automático</li>
</ul>
</details>

<details>
<summary><b>Trainee em IA generativa</b>, Jornada Tech AWS, Santander Open Academy <sub>(mai a jul 2026)</sub></summary>
<br>
<ul>
<li><b>Entre os 50 melhores participantes</b> do programa</li>
<li>Aplicações web próprias em EC2, comparando modelos do Amazon Bedrock por tempo e qualidade de resposta</li>
<li>Estudo de arquiteturas com Lambda, SQS, EventBridge, CloudWatch, X-Ray, Auto Scaling, IAM e VPC</li>
</ul>
</details>

<details>
<summary><b>Analista de TI</b>, Fortbras Autopeças <sub>(abr 2024 a nov 2025)</sub></summary>
<br>
<ul>
<li>Infraestrutura de TI e análise de programas nos ERPs Protheus, Winthor e Phoenix</li>
<li>Controle de usuários e permissões nos ERPs</li>
</ul>
</details>

<details>
<summary><b>Assistente Administrativo (Aprendiz)</b>, Metacom Telecomunicações <sub>(ago 2021 a ago 2023)</sub></summary>
<br>
<ul>
<li>Cadastro de obras e produção de projetos</li>
</ul>
</details>

<details>
<summary><b>Cursos e certificados</b></summary>
<br>
<ul>
<li>Fundamentals of Machine Learning and Artificial Intelligence, AWS Training &amp; Certification (2026)</li>
<li>AWS Cloud Practitioner Essentials e AWS GenAI Fundamentals, TIDWIT (2026)</li>
<li>Gen AI AWS, IA sem Limites, IA Fundamentals e A era dos Agentes IA, TIDWIT</li>
<li>PostgreSQL</li>
<li>British Council English Online, em curso</li>
</ul>
</details>

## Projetos

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/NodeAPI-dark.svg">
  <img src="assets/NodeAPI-light.svg" width="100%" alt="NodeAPI: POST /login, GET /products, PUT /products/:id, DELETE /users/:id">
</picture>
<h3><a href="https://github.com/caetano0062/NodeAPI">NodeAPI</a></h3>
<p>API REST de usuários e produtos, com login por JWT, migrations e seeds.</p>
<p><sub>TypeScript, Express, TypeORM, PostgreSQL</sub></p>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/CinemaAPI-dark.svg">
  <img src="assets/CinemaAPI-light.svg" width="100%" alt="CinemaAPI: GET /filmes, POST /sessoes, POST /ingressos, GET /pedidos">
</picture>
<h3><a href="https://github.com/caetano0062/CinemaAPI">CinemaAPI</a></h3>
<p>API de cinema: filmes, salas, sessões, ingressos e pedidos, documentada com Swagger.</p>
<p><sub>NestJS, Prisma, PostgreSQL</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/WebShop-dark.svg">
  <img src="assets/WebShop-light.svg" width="100%" alt="WebShop: /produtos, /produtos/[id], /carrinho, /sobre">
</picture>
<h3><a href="https://github.com/caetano0062/WebShop">WebShop</a></h3>
<p>Loja virtual com catálogo, busca, página de produto e carrinho.</p>
<p><sub>Next.js, React</sub></p>
<p><a href="https://web-shop-coral.vercel.app">Abrir o site</a></p>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/Cinema_ADM-dark.svg">
  <img src="assets/Cinema_ADM-light.svg" width="100%" alt="Cinema_ADM: cadastro-filmes, cadastro-salas, sessoes, venda-ingressos">
</picture>
<h3><a href="https://github.com/caetano0062/Cinema_ADM">Cinema_ADM</a></h3>
<p>Painel de cinema: filmes, salas, sessões e venda de ingressos.</p>
<p><sub>JavaScript, HTML</sub></p>
<p><a href="https://cinema-adm.vercel.app">Abrir o site</a></p>
</td>
</tr>
</table>

## Tecnologias

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="100%" alt="Java, Node.js, TypeScript, NestJS, Express, JavaScript, React, Next.js, HTML, CSS, AWS, Amazon Bedrock, LLMs, prompt, PostgreSQL, TypeORM, Prisma, Winthor, Protheus, Citel.">
</picture>

## Contato

[LinkedIn](https://www.linkedin.com/in/felipe-caetano-bastos-82311b225/)
