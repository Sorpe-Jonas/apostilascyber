# EPM LCD Credentials Rotation (Rotação de Credenciais em Dispositivos Loosely Connected)

**Trecho ilegível na transcrição original.**

Para mais informações sobre esses cursos, visite o site de treinamento da CyberArk. Contas privilegiadas representam a maior vulnerabilidade de segurança que uma organização enfrenta atualmente. Essas poderosas contas administrativas existem em toda a empresa, incluindo endpoints como laptops corporativos que frequentemente ficam desconectados da rede corporativa por longos períodos. Isso torna difícil para as equipes de segurança e operações cumprir as políticas de segurança.

O principal problema é que contas privilegiadas são exploradas em praticamente todos os ataques cibernéticos, e agentes maliciosos podem usar essas contas para assumir o controle da infraestrutura de TI. As empresas devem instituir sistemas e práticas abrangentes de privileged access security para proteger todos os ativos da empresa, incluindo dispositivos com conexão intermitente.

Antes de prosseguir, vamos definir o que é um loosely connected device. Um loosely connected device é uma máquina que pode entrar ou sair da rede corporativa frequentemente, como laptops. Esses dispositivos também podem ser frequentemente desligados, o que torna desafiador prever quando estarão novamente online e totalmente gerenciáveis.

A solução da CyberArk para loosely connected devices (LCD) é uma integração entre CyberArk Privileged Access Management e Endpoint Privilege Manager que ajuda as organizações a gerenciar melhor a rotação de credenciais em dispositivos com conexão intermitente. Dispositivos loosly connected apresentam desafios únicos, especialmente no que diz respeito ao gerenciamento de senhas e à aplicação de políticas de rotação regular de credenciais. Quando esses endpoints são frequentemente desligados e conectados intermitentemente à rede corporativa, o Central Policy Manager não consegue gerenciar adequadamente as credenciais locais nesses endpoints.

O Central Policy Manager (CPM) é o componente central do PAM que gerencia o ciclo de vida de alteração, verificação e reconciliação das credenciais. O CPM interromperá o gerenciamento automático de uma credencial se **Trecho ilegível na transcrição original.**

Qualquer que seja o método usado para instalar o agente EPM, o pacote de instalação deve ser baixado antes de prosseguir. Conforme citado anteriormente, cada set gerenciado pelo EPM inclui pacotes de instalação únicos para cada sistema operacional suportado. A mídia de instalação pode ser baixada pelo console web do EPM. O download dos pacotes permite ao set administrator instalar o agente em um endpoint específico ou copiar a mídia para um local compartilhado acessível por outros métodos de implantação, como Microsoft SCCM.

Disponibilizar um local compartilhado para os pacotes de instalação fornece flexibilidade à organização para escolher o método de instalação adequado para cada endpoint, permitindo instaladores manuais por usuários finais ou staff de suporte, ou inclusão em estratégias de implantação automatizadas. Para baixar o agente, faça login no servidor EPM com credenciais de set administrator. No menu à esquerda, selecione My Computers e depois Download Agent Installation. Clique no botão de download correspondente ao sistema operacional requerido. Quando solicitado, insira uma installation key para proteger o pacote de instalação, garantindo que apenas pessoal autorizado ou processos automatizados possam executar a instalação. Note que os instaladores Windows 32-bit e 64-bit são distintos — selecione a versão apropriada.

Uma vez baixado o pacote, ele pode ser usado para instalar manualmente o agente em um endpoint ou para copiar a mídia a um local compartilhado para outras formas de instalação. Cada pacote contém uma convenção de nomenclatura padrão correspondente à versão do agente e ao set.

A solução da CyberArk para dispositivos com conexão intermitente tem sido usada por muitos anos para facilitar a rotação de contas de administrador local. O descobrimento e onboarding dessas contas locais sempre foi um desafio organizacional, especialmente para dispositivos que não estão sempre online. Para solucionar isso, a CyberArk lançou uma solução que permite o discovery e o onboarding de contas locais a partir de endpoints Windows, Linux e macOS. Essa solução baseia-se na coleta de dados do agente EPM, que inclui contas locais descobertas em dispositivos loosely connected.

Quando o endpoint se conecta à rede, os dados de credenciais são automaticamente enviados e apresentados na visão de discovered accounts. Isso permite que o CyberArk Privilege Cloud ofereça visibilidade contínua dessas credenciais para que administradores possam analisar e realizar o onboarding manual de credenciais ou ações de exclusão. Esse recurso está disponível via interface de usuário e também pela API.

Embora o descobrimento resolva parte do problema, há novas capacidades de discovery onboarding rules para automatizar o onboarding de contas. Agora é possível definir regras com critérios específicos para o onboarding automático de contas. As discovery rules podem ser aplicadas apenas a contas locais provenientes do EPM inicialmente e futuramente poderão servir para outros tipos de accounts discovered.

Para acessar os novos conjuntos de regras, navegue até Accounts → Discovery → Discovery Rules e clique em Add Rule Set. Para criar um novo conjunto, comece atribuindo um nome. Você recebe um ponto de partida no qual pode definir critérios para a regra. Por exemplo, neste cenário usamos Windows loosely connected devices **Trecho ilegível na transcrição original.**

**Trecho ilegível na transcrição original.**

---

**Observação:** Trechos truncados ou corrompidos na transcrição original foram marcados explicitamente como "**Trecho ilegível na transcrição original.**". Nenhum conteúdo foi inventado; apenas o texto legível foi traduzido e preservado conforme as instruções.
