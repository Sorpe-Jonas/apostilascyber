# Apostila de Certificação CyberArk EPM — Completa

Índice:
- Parte 01 — Página Get Started e recursos iniciais
- Parte 02 — EPM Policies
- Parte 03 — EPM Success Path — Fase 1
- Parte 04 — EPM Success Path — Fase 2
- Parte 05 — EPM Success Path — Fase 3
- Parte 06 — Set Administration
- Parte 07 — Instalação e Remoção do Agente
- Parte 08 — Success Path (Fases)
- Parte 09 — Introdução ao Success Path

- Parte 10 — EPM LCD Credentials Rotation
- Parte 11 — EPM Nuggets

---

## Parte 01 — Página Get Started e recursos iniciais

A página Get Started apresenta ao Set Administrator uma coleção de links de recursos recomendados e blocos para ajudar a iniciar rapidamente a configuração do EPM e da solução EPM. As Agent Deployment Best Practices e EPM Best Practices fornecem links rápidos para a documentação online da CyberArk para EPM, orientando sobre como instalar o agente EPM e casos de uso comuns. O bloco Agent Optimization fornece ao Set Administrator um link rápido para configurar exclusões de outros softwares que o EPM deve excluir e ignorar, para que não interfiram na operação. O bloco Agent's Installation é um link rápido para o EPM Download Center, para acessar e baixar mídias de agente para instalação. O bloco Pre-Defined Configurations fornece ao EPM Set Admin um link rápido para as recomendações e pontos de partida de configuração da CyberArk para implementar inicialmente a solução EPM. Configuration Settings permite ao EPM Set Administrator habilitar ou desabilitar várias configurações de servidor e de agente, dependendo dos requisitos de negócio. Geralmente, as configurações padrão são adequadas; entretanto, ajustes podem ser feitos conforme necessário.

## Parte 02 — EPM Policies

As EPM policies são os blocos de construção das capacidades e funcionalidades do EPM para proteger endpoints. Existem vários tipos e categorias de policies que suportam as diferentes funções e recursos da solução EPM. O propósito das default policies é configurar o comportamento de aplicações que não são cobertas por advanced application policies.

As default policies são separadas em três categorias: Privilege management, protection management e local privileged accounts management. Cada uma das default policies está desabilitada por padrão, mas pode ser habilitada conforme necessário pelo set administrator. Geralmente, as default policies são habilitadas para ajudar a gerenciar e controlar aplicações ou processos que ainda não estão sendo gerenciados por application policies. Essas aplicações são classificadas pelo EPM como unhandled applications.

As default policies de Privilege management fornecem a capacidade de detectar e elevar unhandled applications que o usuário do endpoint está tentando executar com direitos de privilege elevation. Isso oferece ao administrador EPM visibilidade completa e uma trilha de auditoria de quem está executando quais aplicações com privilege elevation, para ajudar a criar e desenvolver advanced application policies que suportem funções de negócio. Além disso, as default policies de Privilege management podem ajudar a proteger contra ataques maliciosos de ransomware, assim como controlar o comportamento de unhandled applications.

As outras default policies podem ajudar a suportar proteção contra roubo de credenciais, auxiliando na remoção de administradores em endpoints locais e integrando a rotação de credenciais com a solução Privilege Access Management Vault da CyberArk para gerenciar contas de administrador local que exigem rotação de credenciais em endpoints que podem não estar sempre conectados online, tornando os métodos tradicionais de rotação da solução PAM Vault mais desafiadores. Ao integrar o EPM com a solução PAM da CyberArk, o agente EPM pode trabalhar junto com o Central Policy Manager, também conhecido como CPM, para rotacionar as credenciais.

### Ações de política

- **Block Policy**: evita que aplicações sejam executadas.
- **Allow Policy**: permite execução normal sem elevation.
- **Elevate Policy**: eleva automaticamente aplicações (sempre executará com privilege elevation).
- **Elevate if necessary**: recomendado para Microsoft Windows — eleva apenas quando solicitado/necessário (funciona com UAC).

## Parte 03 — EPM Success Path — Fase 1

Layer 2 foi projetado para reduzir rapidamente o risco aplicando controles de segurança estritos nos endpoints. Essas policies ajudam a mitigar vetores de ataque comuns, limitar a exposição a ameaças potenciais e criar uma base de enforcement de least privilege em toda a organização. Essas policies fornecem defesa proativa impedindo que invasores utilizem ferramentas legítimas já presentes em um sistema.

O Quick Start Policy Framework só pode ser ativado antes de definir application policies ou ativar outras EPM policies. Se outras policies foram ativadas previamente, será necessário baixar o Quick Start do CyberArk Technical Community Portal e importá-lo manualmente no EPM set. Discovery Audit fornece logging e monitoramento dos eventos detectados pelo Quick Start, permitindo que o administrador obtenha visibilidade sobre quais aplicações são executadas e por quem com privilege elevation.

Principais componentes do discovery audit: events management, policy audit e application catalog. EPM também oferece reporting robusto para relatórios ad hoc e agendados.

## Parte 04 — EPM Success Path — Fase 2

O objetivo da Fase 2 é aplicar least privilege baseado em funções e aumentar a eficiência operacional. As Layer 3 do Quick Start Policy Framework são projetadas para fazer enforcement de least privilege para roles funcionais: conceda privilege elevation somente às funções que realmente precisam. Use políticas just-in-time (JIT) para fornecer acesso ad hoc com tempo controlado e integrar com ticketing para automação quando aplicável.

Definir trusted sources e agrupar aplicações por publisher signatures, instaladores, compartilhamentos de rede e updaters reduz o overhead administrativo.

## Parte 05 — EPM Success Path — Fase 3

Application Control reduz risco e limita superfície de ataque. A abordagem recomendada é faseada: detect mode → restrict mode → block mode. Comece detectando atividades e instaladores, refine policies e exceções, depois migre para restrições e bloqueios graduais, priorizando proteção contra ransomware.

Benefícios: segurança aprimorada, conformidade, produtividade e eficiência operacional. Métricas de sucesso incluem relatórios antes/depois e redução de contas admin locais.

## Parte 06 — Set Administration

Personalize notificações do usuário final por SO (dialog ou balão no Windows; diálogo no macOS). Agent commands (CLI) existem para cada SO: consulte a documentação da CyberArk para parâmetros atualizados. Coleta de support info gera um zip com logs e arquivos relevantes; no Linux o log principal é `EPM.log` em `/var/opt/CyberArk/EPM/log`.

Relatórios disponíveis: event reports, policy reports, endpoint reports, admin audit reports. Use-os para análise e métricas operacionais.

## Parte 07 — Instalação e Remoção do Agente

O EPM agent pode ser distribuído via ferramentas de software distribution (SCCM, Intune, Jamf) ou instalado manualmente (requer admin local). No Windows há Regular agent e Immediate Enforcement Agent (este aplica políticas imediatamente). No macOS e Linux o agente precisa conectar ao servidor após a instalação para obter políticas.

Para imagens/cloning, execute passos de de-identificação para garantir agent IDs únicos. A proteção self-defense do agente impede adulteração; use secure tokens para operações especiais (upgrade, uninstall) fora do console.

Upgrades e uninstall podem ser feitos pelo console; a desinstalação via console não requer secure token.

## Parte 08 — Success Path (Fases)

Resumo: Fase 1 (Rapid risk reduction & Discovery audit), Fase 2 (Role-based least privilege & Operational efficiency), Fase 3 (Application control e maturidade). Cada fase deve ser completada sequencialmente e aplica-se a Windows, macOS e Linux.

## Parte 09 — Introdução ao Success Path

O EPM Success Path é um framework prescritivo para orientar a organização em direção a um modelo de segurança de endpoints escalável, com foco em redução de risco, auditoria, least privilege, eficiência operacional e controles de aplicação.

---

**Trechos ilegíveis na transcrição original foram marcados conforme encontrado nas fontes.**

## Parte 10 — EPM LCD Credentials Rotation

Esta parte aborda a solução da CyberArk para gerenciar a rotação de credenciais em dispositivos com conexão intermitente (loosely connected devices, LCD). Inclui definição de LCD, desafios de discovery e onboarding de contas locais, uso do agente EPM para coletar contas descobertas, e novas discovery onboarding rules para automatizar o processo. Trechos ilegíveis na transcrição original foram marcados no arquivo da parte específica.

## Parte 11 — EPM Nuggets

Esta parte reúne os principais conceitos apresentados nos nuggets do EPM sobre instalação do agente, tokens de software, QuickStart, default policies, role-based access, policies em macOS, trusted sources, UAC e publisher certificates.
