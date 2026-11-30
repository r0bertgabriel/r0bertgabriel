<!-- Header animado com capsule-render -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Robert%20Gabriel&fontSize=50&fontColor=fff&animation=twinkling&fontAlignY=38&desc=Software%20Engineer%20%7C%20Applied%20AI%20%7C%20Systems%20Integration&descAlignY=58&descSize=18" alt="Robert Gabriel — Software Engineer, Applied AI and Systems Integration" />

<!-- Typing SVG animado -->
<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6AD3F7&center=true&vCenter=true&random=false&width=720&lines=Engenharia+de+Software+%26+IA+Aplicada;Sistemas+comerciais%3A+vendas+e+prospec%C3%A7%C3%A3o+%F0%9F%93%88;Seguran%C3%A7a+e+governan%C3%A7a+de+dados+%F0%9F%94%92;Integra%C3%A7%C3%A3o+ponta+a+ponta+para+PMEs+%F0%9F%8F%A2;RevOps%2C+CRM+e+vendas+pelo+WhatsApp+%F0%9F%93%88;Workflows%2C+SLA%2C+aprova%C3%A7%C3%B5es+e+auditoria;OCR+e+extra%C3%A7%C3%A3o+de+documentos+sem+LLM+%F0%9F%93%84;Filas%2C+Webhooks+e+Integra%C3%A7%C3%B5es+%E2%9A%99%EF%B8%8F;ML+Researcher+%40+UFPA%2C+Brazil+%F0%9F%87%A7%F0%9F%87%B7" alt="Animated description of Robert Gabriel's technical profile" />
</div>

<br />

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=r0bertgabriel&color=6AD3F7&style=flat-square&label=Profile+Views" alt="Profile views" />
  <img src="https://img.shields.io/badge/Focus-Sistemas%20Comerciais%20%26%20IA%20Aplicada-6AD3F7?style=flat-square" alt="Focus: Commercial systems and applied AI" />
  <img src="https://img.shields.io/badge/Research-ML%20%40%20UFPA-blueviolet?style=flat-square" alt="Research: Machine Learning at UFPA" />
  <img src="https://img.shields.io/badge/Location-Bel%C3%A9m%2C%20Par%C3%A1%20%F0%9F%87%A7%F0%9F%87%B7-1a6b4a?style=flat-square" alt="Location: Belém, Pará, Brazil" />
</div>

---

## 👨‍💻 Sobre mim

Sou engenheiro de software e gosto de trabalhar no ponto em que negócio e tecnologia se encontram: entender como a empresa realmente opera, desenhar a solução e colocar o sistema para rodar em produção. Minha experiência passa por **engenharia de software e de dados**, **análise e engenharia de sistemas**, **IA aplicada** e **automação**, tanto em código quanto com ferramentas low-code como n8n, Flowise e Kestra. Uso cada uma onde ela resolve melhor.

Hoje minha atuação principal é no **desenvolvimento e integração de sistemas comerciais** voltados a vendas, prospecção e inteligência artificial: CRM, atendimento e venda pelo WhatsApp, prospecção de novos clientes a partir de dados públicos e assistentes de IA que consultam os dados da própria empresa. Tudo isso com **segurança e governança de dados** pensadas desde o início, com controle de acesso por perfil, trilha de auditoria, dados pessoais mascarados e conformidade com a LGPD.

Também desenvolvo **sistemas para empresas de pequeno e médio porte**, com foco em **integração e comunicação ponta a ponta**. Na prática, é tirar a operação de planilhas, e-mails e grupos de mensagem e organizar num fluxo único, em que sistema de gestão, CRM, WhatsApp, e-mail e ferramentas internas conversam entre si e cada etapa fica registrada, do primeiro contato com o cliente até o faturamento.

Em paralelo, faço **pesquisa em machine learning aplicado a redes sem fio** na Faculdade de Computação da **Universidade Federal do Pará (UFPA)** 🇧🇷.

```python
robert = {
    "base": "Belém, Pará 🇧🇷",
    "faz": ["engenharia de software", "IA aplicada", "integração de sistemas", "automação (código e low-code)"],
    "foco": "sistemas comerciais de vendas e prospecção, com governança de dados",
    "pesquisa": "ML para redes sem fio @ UFPA",
    "acredita_em": [
        "monólito modular antes de microsserviço",
        "regra de negócio testada com banco de verdade",
        "extração determinística quando o dado é dinheiro",
        "documentação que alguém de fato lê",
    ],
    "aprendendo": ["Kubernetes", "ML avançado", "segurança de redes"],
}
```

---

## 🏢 Sistemas internos que construí

> Projetos de uso interno, por isso sem código público e sem nome de cliente. O que dá pra mostrar é o problema, a solução e as decisões técnicas.

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3>🏛️ Portal corporativo: de fila de solicitações a plataforma interna</h3>
      <p>
        Começou como um portal para tirar os pedidos internos (viagem, hospedagem, alimentação, logística, manutenção, reembolso e outros) da planilha e do e-mail: cada pedido ganha <strong>protocolo, fila priorizada por SLA e risco, aprovação por nível e alçada de valor</strong> e auditoria de toda transição de status. Em volta desse núcleo foram nascendo os módulos que a empresa usava espalhados em várias ferramentas:
      </p>
      <ul>
        <li><strong>Chat interno</strong> com canais, threads, enquetes, fórum e <em>canvas</em> (documentos colaborativos dentro da conversa, com versões e comentários).</li>
        <li><strong>Wiki e central de conhecimento</strong> com espaços, revisões, revisão periódica de conteúdo, confirmação de leitura e <strong>áudio dos artigos gerado localmente</strong> (TTS com Piper).</li>
        <li><strong>Gestão de trabalho</strong>: projetos, quadros, tarefas com dependências e recorrência, planejamento, reuniões com pauta e ata em PDF, retrospectivas, metas e o "meu dia" de cada pessoa.</li>
        <li><strong>Assistente de IA</strong> que responde com base na wiki e nas solicitações do usuário (busca semântica com embeddings, citação das fontes e registro das perguntas sem resposta), além de servidor MCP.</li>
        <li><strong>Leitura de notas fiscais</strong> num serviço Python isolado, sem acesso à internet: lê o XML pelo schema, o PDF pelo texto e só usa <strong>OCR (PaddleOCR)</strong> em foto e PDF escaneado. Confere os campos contra a chave de acesso e fecha os totais antes de aceitar.</li>
        <li><strong>Formulários</strong> com distribuição, aprovação de respostas e webhooks; <strong>trilhas de aprendizagem</strong> com certificado; <strong>mapeamento de processos</strong> com construtor de workflows; melhoria contínua no formato A3.</li>
        <li><strong>Chamados e ativos de TI</strong> sincronizados com o GLPI, headcount, contratos, fornecedores, qualidade de dados e painéis de saúde operacional e gargalos de capacidade.</li>
      </ul>
      <p>
        Por baixo: monólito modular com fronteiras entre módulos verificadas, workers separados da API, API pública com contrato OpenAPI e tokens com escopo, login com Microsoft Entra ID, anexos em MinIO, tempo real com Socket.IO e rastreamento ponta a ponta com OpenTelemetry e SigNoz. No pipeline de segurança, varredura de vulnerabilidades com Trivy e OWASP ZAP.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
        <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
        <img src="https://img.shields.io/badge/PostgreSQL_17-316192?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white" alt="BullMQ" />
        <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
        <img src="https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square" alt="PaddleOCR" />
        <img src="https://img.shields.io/badge/Piper_TTS-555555?style=flat-square" alt="Piper TTS" />
        <img src="https://img.shields.io/badge/GLPI-002D5A?style=flat-square" alt="GLPI" />
        <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📈 Plataforma de RevOps para varejo e distribuição</h3>
      <p>
        Um sistema operacional da receita: CRM e operação comercial no mesmo lugar, para <strong>distribuidoras B2B e varejo com balcão</strong>. Une contas, identidades e duplicadas numa base de clientes só, com funis, carteira por vendedor, planejador de visitas e promotoria em campo, metas e comissão sobre <strong>faturado menos devolvido</strong>, e não sobre "venda ganha".
      </p>
      <p>
        O WhatsApp é parte do fluxo: atendimento com IA, transcrição local dos áudios, orçamento e pedido montados dentro da conversa. Por cima disso, RFM, churn, reposição preditiva e prospecção de clientes novos na base pública de CNPJ cruzada com IBGE e Google Maps. CPF guardado como HMAC e mascarado na tela, nos logs e no que vai pra IA (LGPD).
      </p>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
        <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
        <img src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp" />
        <img src="https://img.shields.io/badge/LLM-191919?style=flat-square&logo=anthropic&logoColor=white" alt="LLM" />
        <img src="https://img.shields.io/badge/MCP-7B2FBE?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>📅 Agenda de operações de campo</h3>
      <p>
        Agenda de técnicos e equipes que <strong>se recusa a salvar um compromisso impossível</strong>: bloqueia sobreposição de horário e trajeto entre cidades sem tempo de deslocamento suficiente (matriz de viagem), e controla a capacidade de cada colaborador.
      </p>
      <p>
        Em volta da agenda ficam o que a operação usa no dia a dia: confirmação automática com o cliente por WhatsApp, ponto eletrônico, checklists, tickets, aprovações, patrimônio, treinamentos, comunicados, assinatura eletrônica de documentos, relatórios em PDF e Excel, PWA com push e um assistente de IA via MCP. Backend em DDD, com auditoria de cada alteração.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
        <img src="https://img.shields.io/badge/TypeORM-E83524?style=flat-square&logo=typeorm&logoColor=white" alt="TypeORM" />
        <img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white" alt="GraphQL" />
        <img src="https://img.shields.io/badge/BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white" alt="BullMQ" />
        <img src="https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white" alt="Material UI" />
        <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🍽️ Gestão de benefício para equipes de campo</h3>
      <p>
        Controle do benefício de alimentação de quem trabalha em campo. Cada refeição reembolsada precisa ser justificada por uma <strong>ordem de serviço, um ponto e uma distância</strong>, e o saldo de cada colaborador funciona como um <strong>ledger auditável</strong>, lançamento a lançamento.
      </p>
      <p>
        Arquitetura em contextos delimitados, com um teste que <strong>falha o build</strong> se um módulo invadir a fronteira de outro. Outbox transacional no Postgres, worker separado da API e suíte de testes rodando contra Postgres e Redis reais.
      </p>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/PostgreSQL_17-316192?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white" alt="shadcn/ui" />
        <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 Extração de boletos e NF-e sem alucinação</h3>
      <p>
        Ingestão de boletos e notas fiscais em PDF ou foto, com <strong>validação bancária determinística</strong>: módulo 10 e 11, fator de vencimento FEBRABAN e conferência cruzada entre código de barras e linha digitável. Nada de LLM decidindo valor de boleto.
      </p>
      <p>
        Fotos passam por um filtro de qualidade e por normalização com OpenCV (perspectiva, rotação, contraste) antes do OCR local com PaddleOCR. Bloqueio de duplicidade por hash e por código de barras, e dashboard com KPIs, evolução mensal e auditoria de anomalias.
      </p>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square" alt="PaddleOCR" />
        <img src="https://img.shields.io/badge/OpenCV-27338e?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
        <img src="https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PySide6" />
        <img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat-square&logo=react&logoColor=white" alt="Recharts" />
      </p>
    </td>
  </tr>
</table>

---

## 🚀 Outros projetos

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛒 API SaaS multi-tenant para catálogos</h3>
      <p>
        API para catálogos de produtos de varejo e atacado, com isolamento por tenant, <strong>busca semântica (pgvector) e full-text (Meilisearch)</strong>, gestão de estoque e descontos, workers com BullMQ e servidor MCP para que LLMs consultem o catálogo.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white" alt="Fastify" />
        <img src="https://img.shields.io/badge/pgvector-316192?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
        <img src="https://img.shields.io/badge/Meilisearch-FF5CAA?style=flat-square&logo=meilisearch&logoColor=white" alt="Meilisearch" />
        <img src="https://img.shields.io/badge/MCP-7B2FBE?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🎛️ ulanzi-deck-linux</h3>
      <p>
        Cliente Linux não oficial para o stream controller Ulanzi D200, feito por <strong>engenharia reversa do protocolo USB HID</strong>. Tem daemon com hot-reload, CLI, unidade systemd e editor web e desktop para a configuração em YAML.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/USB_HID-555555?style=flat-square&logo=usb&logoColor=white" alt="USB HID" />
        <img src="https://img.shields.io/badge/systemd-30D475?style=flat-square&logo=linux&logoColor=black" alt="systemd" />
      </p>
    </td>
  </tr>
</table>

---

## 🛠️ Tech stack

**Linguagens**

<div align="center">
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&logo=gnubash&logoColor=white" alt="Shell Script" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++" />
</div>

**Backend e APIs**

<div align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white" alt="Fastify" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" alt="GraphQL" />
  <img src="https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white" alt="OpenAPI" />
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="Zod" />
  <img src="https://img.shields.io/badge/BullMQ-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="BullMQ" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/MCP-7B2FBE?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
</div>

**Frontend**

<div align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white" alt="shadcn/ui" />
  <img src="https://img.shields.io/badge/MUI-007FFF?style=for-the-badge&logo=mui&logoColor=white" alt="Material UI" />
  <img src="https://img.shields.io/badge/Recharts-22B5BF?style=for-the-badge&logo=react&logoColor=white" alt="Recharts" />
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="Progressive Web App" />
</div>

**Dados, busca e armazenamento**

<div align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/pgvector-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/TypeORM-E83524?style=for-the-badge&logo=typeorm&logoColor=white" alt="TypeORM" />
  <img src="https://img.shields.io/badge/Meilisearch-FF5CAA?style=for-the-badge&logo=meilisearch&logoColor=white" alt="Meilisearch" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge" alt="Qdrant" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white" alt="MinIO" />
</div>

**Infra, observabilidade e automação**

<div align="center">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Docker_Swarm-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker e Docker Swarm" />
  <img src="https://img.shields.io/badge/Portainer-13BEF9?style=for-the-badge&logo=portainer&logoColor=white" alt="Portainer" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows Server" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/SigNoz-F25733?style=for-the-badge" alt="SigNoz" />
  <img src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Entra ID" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Flowise-FF6B35?style=for-the-badge" alt="Flowise" />
  <img src="https://img.shields.io/badge/Kestra-7B2FBE?style=for-the-badge" alt="Kestra" />
</div>

**Dados, visão computacional e ML**

<div align="center">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/PaddleOCR-0062B0?style=for-the-badge" alt="PaddleOCR" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</div>

---

## 📊 GitHub

<!--
  Cards gerados como SVG estático pelo workflow .github/workflows/profile-cards.yml,
  em vez de instâncias públicas como github-readme-stats.vercel.app, que caem com frequência.
-->
<div align="center">
  <img width="420" src="./profile/stats.svg" alt="GitHub statistics for r0bertgabriel" />
  <img width="420" src="./profile/top-langs.svg" alt="Most used languages by r0bertgabriel" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=r0bertgabriel&theme=tokyonight&hide_border=true&border_radius=10&date_format=j%20M%5B%20Y%5D" alt="GitHub contribution streak for r0bertgabriel" />
</div>

<div align="center">
  <img src="./profile/trophy.svg" alt="GitHub trophies for r0bertgabriel" />
</div>

---

## 🔗 Contato

<div align="center">
  <a href="https://github.com/r0bertgabriel">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" />
  </a>
  <a href="mailto:profissionalrobertgabriel@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Send an email" />
  </a>
</div>

<br />

<!-- A animação abaixo depende do workflow snake.yml no repositório do perfil -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/r0bertgabriel/r0bertgabriel/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/r0bertgabriel/r0bertgabriel/output/github-snake.svg" />
    <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/r0bertgabriel/r0bertgabriel/output/github-snake.svg" />
  </picture>
</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" alt="Footer" />
