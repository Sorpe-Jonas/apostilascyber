# EPM Success Path — Fase 1 (Rapid Risk Reduction e Discovery Audit)

Vamos revisar alguma terminologia.

É recomendado definir sempre parâmetros de aplicação com o caminho completo do arquivo executável e localização de rede quando possível. Pause para revisar as informações exibidas antes de prosseguir.

Layer 2 foi projetado para reduzir rapidamente o risco aplicando controles de segurança estritos nos endpoints. Essas policies ajudam a mitigar vetores de ataque comuns, limitar a exposição a ameaças potenciais e criar uma base de enforcement de least privilege em toda a organização. Essas policies fornecem defesa proativa impedindo que invasores utilizem ferramentas legítimas já presentes em um sistema. Frequentemente, invasores usam utilitários de sistema integrados para contornar medidas de segurança, executar código malicioso e escalar privilégios. Implementando Layer 2 block policies, criamos barreiras que impedem a exploração desses métodos.

Layer 2 policies podem ser customizadas para suportar content handlers autorizados, bloquear novas ameaças e proteger ferramentas de segurança contra adulteração. Essas policies são ativadas automaticamente ao habilitar o Quick Start Policy Framework. O Layer 2 fortalece a segurança do endpoint aplicando controles rígidos enquanto permite customizações operacionais necessárias. As Layer 3 dentro do Quick Start Policy Framework são definidas, porém desativadas por padrão. O EPM Success Path, Fase 1, para redução rápida de risco e discovery audit foca nas Layers 1, 2 e 4 do framework de policies. Layer 4 monitora e audita aplicações que exigem direitos administrativos para executar, porém são aplicações legadas não compatíveis com UAC. Essas aplicações podem contornar o Microsoft user account control.

O Quick Start Policy Framework só pode ser ativado antes de definir application policies ou ativar outras EPM policies. Se outras policies foram ativadas previamente, será necessário baixar o Quick Start do CyberArk Technical Community Portal e importá-lo manualmente no EPM set. Após habilitar o Quick Start, o Policy Framework é totalmente personalizável.

Para configurar as Layer 1 do Quick Start, é preciso definir exceções para plugins, add-ons e extensões iniciados por content handlers, que seriam bloqueados pelas Layer 2. Essas exceções devem ser o mais específicas possível para evitar vulnerabilidades. O administrador pode adicionar aplicações adicionais às policies pré-definidas ou duplicá-las para criar novas policies dentro da hierarquia Layer 1.

Resumo: Layer 2 reduz rapidamente o risco protegendo contra vetores de ataque comuns, enquanto permite que aplicações empresariais autorizadas rodem normalmente. Para Microsoft Windows, Layer 2 segue uma abordagem em três níveis: 2.0 block para software não autorizado que nunca deve executar; 2.0 common attack vectors para content handlers comuns; 2.1 content handlers and restricted tasks para handlers restritos. O administrador deve revisar e ajustar as aplicações pré-definidas conforme o ambiente.

Layer 2 para Apple Mac OS também é suportada e pode ser ajustada conforme necessário.

Customizar Layer 4 segue princípios similares: revisar aplicações pré-definidas e ajustar conforme necessário. Discovery Audit proporciona logging e monitoramento dos eventos detectados pelo Quick Start, permitindo que o administrador obtenha visibilidade sobre quais aplicações são executadas e por quem com privilege elevation.

Discovery Audit é a segunda iniciativa da Fase 1 no EPM Success Path. Ela oferece orientação prescritiva para entender o que está acontecendo no ambiente através de auditoria e monitoramento. Benefícios incluem rastrear tentativas de privilege elevation e descobrir contas locais de administrador automaticamente.

EPM detecta eventos e registra atividades para fornecer visão total. Events Management agrega eventos detectados; filters podem ser aplicados para visualizar subconjuntos. Application Catalog permite escanear endpoints para determinar aplicações instaladas e criar baseline. Policy Audit fornece informações detalhadas sobre eventos gerados por application policies com auditoria habilitada.

Eventos acionados por Quick Start aparecem em policy audit apenas se o audit logging estiver habilitado. O application catalog agrega aplicações detectadas para permitir decisões sobre autorizar ou remover software.

Como pilares do discovery audit: events management, policy audit e application catalog.

EPM também fornece reporting robusto para relatórios ad hoc e agendados, ajudando a medir progresso (por exemplo, número de contas de administrador locais antes e depois da remoção).

Esta lição conclui aqui. **Trecho ilegível na transcrição original.**
