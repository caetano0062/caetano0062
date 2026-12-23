<p>
<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="assets/player-cel-dark.svg"><source media="(max-width: 767px)" srcset="assets/player-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/player-dark.svg"><img src="assets/player-light.svg" align="top" alt="Felipe Caetano, Analista de Sistemas WMS. Interesses: Engenheiro de Software, AI Engineer e Business Analyst. Player de música com fotos dele como capas e as faixas rich foreva, Phantom, All Roads Lead to Rome e howdidimakeumine."></picture>
</p>

<p>
<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="assets/apresentacao-cel-dark.svg"><source media="(max-width: 767px)" srcset="assets/apresentacao-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/apresentacao-dark.svg"><img src="assets/apresentacao-light.svg" align="top" alt="Sou formando em Engenharia de Software e Analista de Sistemas WMS na Kaizen Solutions, em Goiânia. Meu trabalho é achar a causa dos problemas: leio o código, investigo o PostgreSQL e proponho melhorias. Comecei como cadista em telefonia, passei pela área de TI e hoje atuo entre a tecnologia e a logística, com regras de negócio, integrações entre ERP e WMS e processos de armazém. Quero crescer em computação em nuvem, dados e Inteligência Artificial, unindo o que já sei de SQL, sistemas e negócio para criar soluções que resolvam problemas reais."></picture>
</p>

<h3>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/titulo-experiencia-dark.svg"><img src="assets/titulo-experiencia-light.svg" align="top" alt="Experiência"></picture>
</h3>

<p>
<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="assets/carreira-cel-dark.svg"><source media="(max-width: 767px)" srcset="assets/carreira-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/carreira-dark.svg"><img src="assets/carreira-light.svg" align="top" alt="Linha do tempo: Metacom de 2021 a 2023, Fortbras de 2024 a 2025, Kaizen desde novembro de 2025, Jornada AWS em 2026. Clique em um cargo abaixo para ver o que fiz nele."></picture>
</p>

<details>
<summary><picture><source media="(max-width: 1240px) and (prefers-color-scheme: dark)" srcset="assets/cargo-kaizen-cel-dark.svg"><source media="(max-width: 1240px)" srcset="assets/cargo-kaizen-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/cargo-kaizen-dark.svg"><img src="assets/cargo-kaizen-light.svg" align="middle" alt="Analista de Sistemas WMS, Kaizen Solutions, nov 2025 até hoje"></picture></summary>
<br>
<p>Sou o elo entre o cliente, a operação do armazém e o desenvolvimento. Trabalho com <b>integrações entre ERP e WMS</b>, banco de dados e regras de negócio. Quando algo para, investigo no banco e no código, resolvo o que está ao meu alcance e, quando o sistema precisa mudar, escrevo o ticket com cenário, evidências e causa provável. Já são <b>mais de 50 tickets</b> entre os que abri e os que atendi.</p>
<p><b>O que eu faço</b></p>
<ul>
<li><b>Investigação de erros:</b> pedidos, cargas, estoque, conferência e inventário</li>
<li><b>Relatórios em SQL:</b> crio e altero consultas conforme a necessidade de cada cliente</li>
<li><b>Regras e parâmetros:</b> explico o processo, confiro a configuração e oriento o fluxo correto</li>
<li><b>Atualização de versão:</b> testo em contingência e depois passo para produção</li>
<li><b>Melhorias:</b> transformo dificuldades repetidas dos clientes em propostas para o produto</li>
</ul>
<p><b>Integrações entre ERP e WMS</b></p>
<ul>
<li><b>Do ERP para o WMS:</b> acompanho a chegada de produtos, pedidos, cargas, notas e preços</li>
<li><b>Do WMS para o ERP:</b> verifico o retorno da separação e da conferência, que libera o faturamento, e o envio do inventário</li>
<li><b>Ajustes:</b> altero as consultas SQL da integração para trazer só o que o cliente precisa</li>
<li><b>Diagnóstico:</b> comparo os dados dos dois sistemas e leio o código da integração para achar onde a informação se perdeu</li>
</ul>
<p><b>Com o que trabalho</b></p>
<ul>
<li><b>Banco de dados:</b> PostgreSQL</li>
<li><b>Código:</b> leitura de Java, no servidor e nas integrações, e de TypeScript, na interface</li>
<li><b>ERPs:</b> integrações com Winthor e Sankhya</li>
<li><b>Processos do armazém:</b> recebimento, conferência, endereçamento, crossdocking, reposição, separação, expedição, inventário e auditoria</li>
<li><b>Atendimento:</b> Zoho Desk e chat</li>
<li><b>IA:</b> apoio na leitura do código e na análise dos casos</li>
</ul>
<p><b>Como faço uma análise</b></p>
<ol>
<li>Entendo o relato e separo um exemplo real: pedido, carga ou produto</li>
<li>Confiro a versão e os parâmetros do cliente</li>
<li>Consulto o banco e comparo com o que está no ERP</li>
<li>Leio o código daquela rotina para achar onde o comportamento muda</li>
<li>Reproduzo o cenário para confirmar a causa</li>
<li>Resolvo ou abro o ticket com o passo a passo, o esperado, o obtido, as evidências e uma sugestão de correção</li>
<li>Acompanho até a entrega e peço a validação do cliente</li>
</ol>
<p><b>Problemas que investiguei</b></p>
<table>
<tr><th align="left" width="50%">Problema</th><th align="left" width="50%">O que eu fiz</th></tr>
<tr><td valign="top">Pedidos constavam como enviados ao ERP sem o ERP ter concluído, e isso bloqueava o faturamento.</td><td valign="top">Rastreei a causa provável no código: o pedido era marcado como enviado antes da confirmação do ERP. Sugeri marcar só depois e reprocessar os que ficaram presos.</td></tr>
<tr><td valign="top">Peso e volume absurdos vindos do ERP estouravam um campo do banco e paravam a tela de expedição.</td><td valign="top">Encontrei o estouro, propus limites para os valores e ativei um trigger no PostgreSQL até a correção definitiva, que já foi desenvolvida.</td></tr>
<tr><td valign="top">Um pedido alterado no ERP depois de integrado não gerava mapa de separação.</td><td valign="top">Comparei o pedido nos dois sistemas e vi que os itens eram atualizados, mas o total do cabeçalho não.</td></tr>
<tr><td valign="top">O endereçamento de crossdocking falhava quando a identificação de um palete era reaproveitada.</td><td valign="top">Reproduzi o erro do início ao fim, apontei a causa e gravei um vídeo como evidência. Já foi corrigido.</td></tr>
<tr><td valign="top">Conferências antigas eram finalizadas, mas o percentual não atualizava no painel.</td><td valign="top">Descobri que a busca usava a data de geração e propus usar a data de finalização. Já foi corrigido.</td></tr>
<tr><td valign="top">Uma carga inteira ficava sem mapa de separação por causa de estoque vencido, sem nenhum aviso.</td><td valign="top">Propus um parâmetro opcional e uma mensagem de erro clara, com o endereço e a validade.</td></tr>
<tr><td valign="top">O preço de um produto não atualizava quando o valor já tinha existido antes.</td><td valign="top">Identifiquei a regra que só considerava o registro mais recente e levei o caso ao desenvolvimento.</td></tr>
<tr><td valign="top">Ao cancelar um armazenamento, o estoque sumia do endereço no sistema, mas a mercadoria continuava lá.</td><td valign="top">Propus gerar uma ordem de movimentação de retorno.</td></tr>
</table>
<p><b>O que resolvi direto</b></p>
<ul>
<li>Relatórios sob medida: recebimento, entrada e armazenamento, produtividade, controle de lote, validade, cortes, reposição e ocupação de paletes</li>
<li>Filtro por filial em todos os relatórios de um cliente</li>
<li>Integração trazendo só produtos de revenda, sem itens de consumo que atrapalhavam o inventário</li>
<li>Itens que entravam na nota errada quando duas notas tinham o mesmo número</li>
<li>Chegada de pedidos que parava de tempos em tempos, estabilizada com reinício automático</li>
</ul>
<p><b>Melhorias que propus</b></p>
<ul>
<li>Aviso de erro com link direto para a tela de correção</li>
<li>Mensagem que diz ao cliente como resolver um pedido que está em outra carga, sem precisar do suporte</li>
<li>Exportação para Excel e ordenação de colunas no gerador de relatórios</li>
<li>Seleção de várias etiquetas de uma vez para reimprimir</li>
<li>Tela para o cliente limpar a fila de impressão com erro</li>
<li>Registro de quem desligou um serviço automático</li>
</ul>
</details>

<details>
<summary><picture><source media="(max-width: 1240px) and (prefers-color-scheme: dark)" srcset="assets/cargo-aws-cel-dark.svg"><source media="(max-width: 1240px)" srcset="assets/cargo-aws-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/cargo-aws-dark.svg"><img src="assets/cargo-aws-light.svg" align="middle" alt="Trainee em IA generativa, Jornada Tech AWS, Santander Open Academy, mai a jul 2026"></picture></summary>
<br>
<p>O <b>Santander Jornada Tech AWS</b> é um programa gratuito de formação em tecnologia do Santander com a Amazon Web Services. Ofereceu 50.000 bolsas para todo o Brasil, com duas trilhas on-line: IA generativa e computação em nuvem. Eu fiz a de <b>IA generativa</b>.</p>
<p><b>Como funcionou</b></p>
<ul>
<li><b>Seleção:</b> inscrição com teste de conhecimentos</li>
<li><b>Curso:</b> cerca de dois meses de aulas on-line, com avaliação no final</li>
<li><b>Certificação:</b> os 50 participantes com melhor desempenho ganharam a prova oficial da AWS</li>
</ul>
<p><b>Meu resultado</b></p>
<ul>
<li><b>Entre os 50 melhores participantes</b> do programa</li>
</ul>
<p><b>Tópicos de IA generativa</b></p>
<ul>
<li>O que é IA generativa e como ela surgiu</li>
<li>Como as máquinas são treinadas para aprender</li>
<li>Serviços e ferramentas de IA da AWS e seus benefícios</li>
<li>Bootcamp com as soluções de IA generativa da AWS</li>
<li>Preparação para a certificação AWS Certified AI Practitioner (AIF-C01)</li>
</ul>
<p><b>Tópicos de nuvem</b></p>
<p>Também concluí o curso AWS Cloud Practitioner Essentials, sobre os fundamentos da nuvem:</p>
<ul>
<li>Computação com Amazon EC2 e armazenamento com Amazon S3</li>
<li>Identidade e acesso com IAM</li>
<li>Monitoramento com CloudWatch e balanceamento de carga</li>
<li>Arquitetura, migração de dados e nuvem híbrida</li>
</ul>
<p><b>O que coloquei em prática</b></p>
<ul>
<li>Aplicações web próprias em EC2, comparando modelos do Amazon Bedrock por tempo e qualidade de resposta</li>
<li>Estudo de arquiteturas com Lambda, SQS, EventBridge, CloudWatch, X-Ray, Auto Scaling, IAM e VPC</li>
</ul>
<p><a href="https://app.santanderopenacademy.com/pt-BR/program/santander-jornada-tech-aws">Conhecer o programa</a></p>
</details>

<details>
<summary><picture><source media="(max-width: 1240px) and (prefers-color-scheme: dark)" srcset="assets/cargo-fortbras-cel-dark.svg"><source media="(max-width: 1240px)" srcset="assets/cargo-fortbras-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/cargo-fortbras-dark.svg"><img src="assets/cargo-fortbras-light.svg" align="middle" alt="Analista de TI, Fortbras Autopeças, abr 2024 a nov 2025"></picture></summary>
<br>
<ul>
<li>Infraestrutura de TI e análise de programas nos ERPs Protheus, Winthor e Phoenix</li>
<li>Controle de usuários e permissões nos ERPs</li>
</ul>
</details>

<details>
<summary><picture><source media="(max-width: 1240px) and (prefers-color-scheme: dark)" srcset="assets/cargo-metacom-cel-dark.svg"><source media="(max-width: 1240px)" srcset="assets/cargo-metacom-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/cargo-metacom-dark.svg"><img src="assets/cargo-metacom-light.svg" align="middle" alt="Cadista, Metacom Telecomunicações, ago 2021 a ago 2023"></picture></summary>
<br>
<ul>
<li>Elaborei e executei projetos de telefonia no AutoCAD</li>
<li>Mapeei os locais de atuação da equipe de frota para a instalação de redes telefônicas</li>
<li>Fiz o cadastro das obras</li>
</ul>
</details>

<details>
<summary><picture><source media="(max-width: 1240px) and (prefers-color-scheme: dark)" srcset="assets/cargo-cursos-cel-dark.svg"><source media="(max-width: 1240px)" srcset="assets/cargo-cursos-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/cargo-cursos-dark.svg"><img src="assets/cargo-cursos-light.svg" align="middle" alt="Cursos e certificados"></picture></summary>
<br>
<table>
<tr><th align="left">Curso</th><th align="left">Emitido por</th><th align="left">Credencial</th></tr>
<tr><td>AWS Cloud Practitioner Essentials</td><td>TIDWIT, jun 2026</td><td><a href="https://awstreinabrasil.ontidwit.com/badge?id=b916be10-5707-4331-b33d-40316e97fe3d">Ver credencial</a></td></tr>
<tr><td>AWS GenAI Fundamentals</td><td>TIDWIT, abr 2026</td><td><a href="https://awstreinabrasil.ontidwit.com/badge?id=2675477b-78ee-4938-a9d7-c9783ad5a1ad">Ver credencial</a></td></tr>
<tr><td>AWS AI Fundamentals</td><td>TIDWIT, jun 2026</td><td><a href="https://awstreinabrasil.ontidwit.com/badge?id=efd66f38-5bc6-4b49-96fc-ebe497405cec">Ver credencial</a></td></tr>
<tr><td>AWS Cloud Fundamentals</td><td>TIDWIT, abr 2026</td><td><a href="https://awstreinabrasil.ontidwit.com/badge?id=f73b00d6-9e22-4cd0-b231-82b9512ae805">Ver credencial</a></td></tr>
<tr><td>IA sem Limites</td><td>TIDWIT, jun 2026</td><td><a href="https://awstreinabrasil.ontidwit.com/badge?id=c6841ec2-8940-44be-a4b3-495fc5abdd25">Ver credencial</a></td></tr>
<tr><td>A era dos Agentes de IA</td><td>TIDWIT, jun 2026</td><td><a href="https://awstreinabrasil.ontidwit.com/badge?id=da677a5d-8244-486d-ad53-d5f6f738904a">Ver credencial</a></td></tr>
<tr><td>Como se destacar como dev JR na sua equipe</td><td>TIDWIT, mai 2026</td><td><a href="https://awstreinabrasil.ontidwit.com/badge?id=6ad1ee9b-9eb6-4951-b2b4-9f03348bcdee">Ver credencial</a></td></tr>
<tr><td>Descomplicando WMS, Masterclass</td><td>Kaizen Solutions, jan 2026</td><td><a href="https://kaizensolutions.trainercentralsite.com/credential-validation?credentialId=OKL3GHI6IQVNO">Ver credencial</a></td></tr>
</table>
<p><b>Outros cursos</b></p>
<ul>
<li>Fundamentals of Machine Learning and Artificial Intelligence, AWS Training &amp; Certification (2026)</li>
<li>PostgreSQL, Alura, realizado em empresa</li>
<li>PostgreSQL: Views, Sub-consultas e Funções, Alura, realizado em empresa</li>
<li>HTML5, OneBitCode (jun 2025), credencial 360099</li>
<li>CSS3, OneBitCode (jul 2025), credencial 360096</li>
<li>British Council English Online, em curso</li>
</ul>
</details>

<h3>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/titulo-tecnicas-dark.svg"><img src="assets/titulo-tecnicas-light.svg" align="top" alt="Técnicas e tecnologias"></picture>
</h3>

<p>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/tecnica-sql-dark.svg"><img src="assets/tecnica-sql-light.svg" align="top" alt="SQL e PostgreSQL: Relatórios sob medida, análise de erros no banco e triggers."></picture><picture
><source media="(prefers-color-scheme: dark)" srcset="assets/tecnica-wms-dark.svg"><img src="assets/tecnica-wms-light.svg" align="top" alt="Processos de WMS: Recebimento, separação, expedição, crossdocking e inventário."></picture><picture
><source media="(prefers-color-scheme: dark)" srcset="assets/tecnica-integracoes-dark.svg"><img src="assets/tecnica-integracoes-light.svg" align="top" alt="Integrações ERP e WMS: Consultas de integração, status de pedidos e divergências de dados."></picture><picture
><source media="(prefers-color-scheme: dark)" srcset="assets/tecnica-ia-dark.svg"><img src="assets/tecnica-ia-light.svg" align="top" alt="IA generativa e AWS: Amazon Bedrock, EC2, LLMs e engenharia de prompt."></picture>
</p>

<p>
<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="assets/stack-cel-dark.svg"><source media="(max-width: 767px)" srcset="assets/stack-cel-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" align="top" alt="PostgreSQL, SQL, Winthor, Protheus, Citel, Phoenix, Jaspersoft, AWS, Amazon Bedrock, EC2, LLMs, prompt, Java, JavaScript, TypeScript, Node.js, NestJS, Express, React, Next.js, HTML, CSS, TypeORM, Prisma."></picture>
</p>

<h3>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/titulo-projetos-dark.svg"><img src="assets/titulo-projetos-light.svg" align="top" alt="Projetos"></picture>
</h3>

<p>
<a href="https://github.com/caetano0062/NodeAPI"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/NodeAPI-dark.svg"><img src="assets/NodeAPI-light.svg" align="top" alt="NodeAPI: API REST de usuários e produtos, com login por JWT, migrations e seeds. TypeScript, Express, TypeORM, PostgreSQL."></picture></a><a
href="https://github.com/caetano0062/CinemaAPI"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/CinemaAPI-dark.svg"><img src="assets/CinemaAPI-light.svg" align="top" alt="CinemaAPI: API de cinema: filmes, salas, sessões, ingressos e pedidos, documentada com Swagger. NestJS, Prisma, PostgreSQL."></picture></a><a
href="https://github.com/caetano0062/WebShop"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/WebShop-dark.svg"><img src="assets/WebShop-light.svg" align="top" alt="WebShop: Loja virtual com catálogo, busca, página de produto e carrinho. Next.js, React."></picture></a><a
href="https://github.com/caetano0062/Cinema_ADM"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/Cinema_ADM-dark.svg"><img src="assets/Cinema_ADM-light.svg" align="top" alt="Cinema_ADM: Painel de cinema: filmes, salas, sessões e venda de ingressos. JavaScript, HTML."></picture></a>
</p>

<p>
<a href="https://web-shop-coral.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/botao-webshop-dark.svg"><img src="assets/botao-webshop-light.svg" align="top" alt="Abrir a WebShop"></picture></a><a
href="https://cinema-adm.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/botao-cinema-dark.svg"><img src="assets/botao-cinema-light.svg" align="top" alt="Abrir o Cinema_ADM"></picture></a>
</p>

<p>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sql-dark.svg"><img src="assets/sql-light.svg" align="top" alt="Cargo: Analista de Sistemas WMS. Empresa: Kaizen Solutions. Formação: Engenharia de Software, 7º período. Foco: IA generativa na AWS. Prêmio: Top 50 da Jornada Tech AWS 2026."></picture><picture
><source media="(prefers-color-scheme: dark)" srcset="assets/letra-dark.svg"><img src="assets/letra-light.svg" align="top" alt="Mateus 6:27-30, 34. Qual de vós, por ansioso que esteja, pode acrescentar um côvado ao curso da sua vida? E por que andais ansiosos quanto ao vestuário? Considerai como crescem os lírios do campo: eles não trabalham, nem fiam. Eu, contudo, vos afirmo que nem Salomão, em toda a sua glória, se vestiu como qualquer deles. Ora, se Deus veste assim a erva do campo, que hoje existe e amanhã é lançada no forno, quanto mais a vós outros, homens de pequena fé? Portanto, não vos inquieteis com o dia de amanhã, pois o amanhã trará os seus cuidados; basta ao dia o seu próprio mal."></picture>
</p>

<h3>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/titulo-contato-dark.svg"><img src="assets/titulo-contato-light.svg" align="top" alt="Contato"></picture>
</h3>

<p>
<a href="https://www.linkedin.com/in/felipe-caetano-bastos-82311b225/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/capa-linkedin-dark.svg"><img src="assets/capa-linkedin-light.svg" align="top" alt="LinkedIn: Fale comigo por lá"></picture></a><a
href="https://www.instagram.com/caetano_basto?jplx=NGJvcms5NmxwNDcz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/capa-instagram-dark.svg"><img src="assets/capa-instagram-light.svg" align="top" alt="Instagram: @caetano_basto"></picture></a><a
href="https://open.spotify.com/search/rich%20foreva%20Trefuego"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/capa-playlist-dark.svg"><img src="assets/capa-playlist-light.svg" align="top" alt="rich foreva: Trefuego, no Spotify"></picture></a>
</p>
