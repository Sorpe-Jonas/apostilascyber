# EPM Success Path — Fase 2 (Role-Based Least Privilege e Eficiência Operacional)

Esta seção fornece uma visão geral da Fase 2 do EPM Success Path. O objetivo da Fase 2 é aplicar least privilege baseado em funções e aumentar a eficiência operacional. As Layer 3 do Quick Start Policy Framework são projetadas para fazer enforcement de least privilege para roles funcionais: conceda privilege elevation somente às funções que realmente precisam.

À medida que a maturidade das policies de least privilege evolui, o uso de default policies para elevação deve migrar para discovery controlado, usando apenas a default policy para detectar unhandled applications, evitando concessões desnecessárias de privilégios. Utilize políticas just-in-time (JIT) baseadas em funções para conceder acesso ad hoc com tempo controlado, autorizando recursos de TI a executar tarefas fora do escopo das policies funcionais definidas na Layer 3. Isso fornece às pessoas certas, no momento certo, o acesso correto para completar tarefas operacionais sem prejudicar a produtividade.

Considere automatizar requests e workflows de aprovação JIT integrando com o sistema de ticketing da empresa. Cada solicitação e aprovação deve ser rastreada, fornecendo um registro claro de quem solicitou, para quais endpoints, com quais privilégios, por quanto tempo. Esses dados ajudam a refinar as policies funcionais na Layer 3 e a reduzir o volume de solicitações JIT com o tempo.

Enforcing least privilege começa com fronteiras claras, responsabilidades e separação de funções. Exemplo prático: em uma organização, as credenciais de acesso físico (badge) fornecem acesso geral, enquanto só a equipe de servidores precisa de acesso ao data center. Da mesma forma, endpoints devem operar com perfis de usuário padrão e apenas funções autorizadas devem receber elevação quando necessário.

O EPM ajuda a mapear políticas funcionais baseadas em eventos de discovery (events management e policy audit) coletados na Fase 1. Policies funcionais são mapeamentos lógicos de aplicações e tarefas que equipes autorizadas precisam executar. À medida que as policies evoluem, tentativas de executar aplicações não aprovadas serão bloqueadas ou redirecionadas para requests de acesso, e os logs devem ser revisados para ajustar as policies.

As Layer 3 do Quick Start incluem templates de policies pré-definidos para roles comuns que podem ser personalizados ou duplicados. A Layer 3.0 é o ponto de partida e a Layer 3.1 provê suporte para aplicações modernas compatíveis com UAC.

Quando ainda existem lacunas de privilégios operacionais, utilize JIT para fornecer acesso temporário restrito em vez de dar direitos de administrador completos a um usuário permanentemente.

Manter eficiência operacional é vital. Use automação e integração (APIs, ticketing, AI para vetar policies) para equilibrar segurança e produtividade. Defina trusted sources para agrupar conjuntos de aplicações confiáveis (publisher signatures, instaladores, compartilhamentos de rede, updaters) de forma a reduzir overhead administrativo.

Definir trusted sources reduz necessidade de políticas granulares por aplicação e permite que EPM trate coleções de software autorizadas como seguras.

Esta lição conclui aqui. **Trecho ilegível na transcrição original.**
