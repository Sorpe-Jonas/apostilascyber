# EPM Success Path — Fase 3 (Application Control e Maturidade)

Application Control.

À medida que a maturidade das policies avança, o bloqueio padrão de unhandled applications pode ser ativado para permitir apenas aplicações definidas por policies do EPM, impedindo que aplicações não autorizadas sejam executadas. Application Controls podem ser definidos para reduzir risco e limitar a superfície de ataque nos endpoints. Habilitar a policy padrão para bloquear todas as unhandled applications instrui o EPM a impedir quaisquer executáveis, instaladores ou aplicações não reconhecidas de rodarem.

No entanto, se a maturidade da implementação e das policies não tiver definido o conjunto de aplicações autorizadas necessárias, o bloqueio padrão pode prejudicar a experiência do usuário. Alternativamente, controles de aplicação podem ser habilitados para restringir recursos acessíveis por unhandled applications em vez de bloqueá-las totalmente (por exemplo, acesso à internet, memória compartilhada, locais do file system ou chaves de registro no Windows).

Habilitar application controls para restringir acesso a recursos fornece forte segurança sem impedir a execução de unhandled applications. Além disso, o EPM suporta settings de proteção contra ransomware para detectar e bloquear ataques maliciosos.

Ao implementar application controls, recomenda-se adotar uma abordagem faseada: começar em detect mode para descobrir comportamentos e coletar eventos em events management, identificar falsos positivos e adicionar exceções; quando o volume/frequência de eventos diminuir, migrar para restrict mode para aplicar inspeções e restrições; por fim, aplicar block mode para impedir definitivamente atividades não autorizadas.

Detecte primeiro instaladores e atividades de download da internet, analise events management e crie trusted sources para autorizar publishers e instaladores confiáveis. À medida que a detecção e refinamento avançam, planeje a migração para restrict e depois block, começando por proteção contra ransomware.

Resultados esperados ao seguir esse framework:
- Segurança aprimorada: proteger endpoints contra ransomware, living-off-the-land, zero-days.
- Conformidade e governança: melhor visibilidade e auditoria quanto a privilégios e atividade de aplicações.
- Produtividade: políticas baseadas em roles e elevação transparente reduzem interrupções.
- Eficiência operacional: reduzir tickets, automatizar workflows.

Métricas de sucesso: relatórios antes/depois (por exemplo, número de contas admin locais), redução de pedidos JIT e melhoria no tempo de resolução de solicitações.

Esta lição conclui aqui. **Trecho ilegível na transcrição original.**
