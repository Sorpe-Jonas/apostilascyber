# EPM Nuggets

Este material reúne diferentes nuggets sobre instalação, políticas, tokens de software, QuickStart, role-based access e critérios de definição em endpoints macOS.

## Kit de instalação do agente EPM

O kit de instalação do agente EPM pode ser obtido por meio do console do EPM. No console, navegue até a seção My Computer e selecione Download Center para localizar os agentes para cada plataforma suportada. Também é possível obter os kits por meio das APIs do EPM, com instruções detalhadas disponíveis na documentação online.

O componente principal do kit é o binary, que funciona como executável de instalação. Esse binary contém os componentes do agente, inicialmente em estado não configurado, sem detalhes específicos de tenant ou set ao qual se conectará. O próximo componente é o arquivo de configuração, que reúne as informações necessárias para associar o binary a um tenant e set específicos. Por fim, o kit inclui a installation key, um identificador único gerado para o arquivo de configuração que acompanha. Essa chave deve ser copiada e armazenada com segurança, pois é exigida para instalações manuais ou ao empacotar o agente para implantação.

Embora os componentes do kit permaneçam os mesmos, os tipos de arquivo variam conforme o sistema operacional. O pacote para Windows contém o arquivo de configuração e um binary em formato MSI. Sistemas de deployment como SCCM e Intune podem empacotar o agente para instalação silenciosa em cada endpoint. O pacote para macOS contém um binary em formato de app e um arquivo de configuração. O pacote para Linux contém um tarball e um arquivo de configuração para comunicação com os serviços do EPM.

## Instalação manual no Linux

O agente EPM é necessário para o enforcement de policies em cada endpoint. Sem o agente, as policies não podem ser aplicadas.

Após autenticar no console do EPM, acesse Download Center, selecione a aba Linux e escolha a distribuição compatível. O kit de instalação inclui um tarball e um arquivo de configuração usados para comunicação com o serviço EPM. O kit também fornece uma installation key específica. Copie a chave e guarde em local seguro. Em seguida, copie o kit para o endpoint e extraia o conteúdo. Com prompt de root ou utilizando sudo, instale o pacote contido no tarball. Esse pacote inclui o daemon do EPM. Em seguida, execute o comando de ativação do EPM CLI apontando para o arquivo de configuração e informando a installation key. Após isso, execute o comando de status do EPM CLI para verificar conectividade ao serviço e download de policies. O agente é instalado com sucesso no endpoint Linux.

## Instalação manual no macOS

O processo no macOS segue o mesmo princípio. Após autenticar no console do EPM, acesse Download Center, selecione a aba macOS e escolha a versão compatível. O kit contém um binary em formato de app e um arquivo de configuração. Copie a installation key e guarde com segurança. Extraia o conteúdo do pacote, incluindo o arquivo zip do instalador, e execute o instalador do CyberArk EPM. Siga o assistente, informe o caminho do arquivo de configuração e a installation key quando solicitado, e aprove as extensões de sistema exigidas para concluir a instalação. Após a conclusão, o agente fica instalado com sucesso no endpoint macOS.

## Tokens de software

Os software tokens são códigos gerados especificamente para permitir interação do agente EPM em cenários de manutenção ou diagnóstico. Eles são utilizados quando é necessário desabilitar temporariamente parte da self-defense do agente para realizar atualizações, testes ou investigação de problemas. Por segurança, recomenda-se gerar tokens apenas para os agentes que realmente serão trabalhados, com expiração controlada e, quando possível, com escopo limitado.

Casos de uso comuns incluem:

- testes de dispositivos loosely connected;
- upgrades de agentes via ferramentas de distribuição como SCCM, Intune ou Jamf;
- diagnóstico e suporte com a CyberArk.

## QuickStart e Fase 1

QuickStart é um conjunto de starter policies criado para reduzir risco imediatamente, sem impactar a experiência do usuário, ao mesmo tempo em que fornece uma base lógica para evolução das policies. Para ativar o QuickStart, acesse Policies no menu de navegação, abra Policy Recommendations, localize QuickStart e clique em Activate QuickStart.

As policies do QuickStart são organizadas em camadas:

- Layer 1: exceções para aplicações conhecidas e boas, como plugins e content handlers aprovados;
- Layer 2: fechamento de vetores de ataque comuns e restrição de tarefas e aplicações que não devem ser alteradas pelo usuário final;
- Layer 3: definição de access baseado em funções, com políticas voltadas a usuários ou grupos específicos;
- Layer 4: descoberta de necessidades de elevação administrativa e geração de eventos para análise.

Na Fase 1, o objetivo é implantar e customizar o QuickStart, remover usuários do grupo de administradores e iniciar o processo de descoberta de necessidades reais de elevação.

## Default policies e out-of-the-box policies

As default policies permitem configurar o comportamento de aplicações que não são cobertas por application policies explícitas. Elas podem ser aplicadas globalmente ou a grupos/máquinas específicas, dependendo do cenário.

Os modos mais comuns são:

- Off: a policy está inativa;
- Detect: ações e elevações são auditadas e enviadas para o events management;
- Restrict: a aplicação pode rodar, mas recebe controles adicionais sobre recursos e ações;
- Block: aplicações não autorizadas são bloqueadas, com tentativas registradas para análise.

As out-of-the-box policies fornecem proteção imediata ainda antes da maturação completa das policies. Entre elas, destacam-se policies de detecção, proteção básica e QuickStart.

## Role-based access

O role-based access é preferível ao modelo de policies individuais quando o objetivo é escalar a gestão de privilégios sem perder controle. Em vez de criar policies específicas por usuário, as policies são associadas a um papel funcional, e todos os membros desse papel recebem o acesso apropriado.

Essa abordagem reduz esforço administrativo, facilita onboarding e offboarding e ajuda a evitar privilege creep. Quando não existem papéis formais pré-definidos, pode-se iniciar a partir de um papel simples baseado em grupo ou função, para depois refinar em papéis mais específicos.

## Definições no macOS

No macOS, critérios de definição podem ser baseados em diferentes atributos, como checksum do arquivo, certificado do publisher, nome do arquivo, localização do arquivo, bundle ID, versão do arquivo e outros metadados. O checksum é o critério mais específico, mas é custoso de manter. O publisher certificate é o próximo mais seguro, enquanto o nome de arquivo é considerado fraco e facilmente manipulado. A localização do arquivo é mais confiável quando está protegida contra alteração, como pastas do sistema ou aplicativos. O bundle ID é um identificador único do aplicativo no ecossistema Apple.

## Tipos de policies do EPM

O EPM suporta diversos tipos de policies, incluindo:

- Advanced application policies;
- Trust application policies;
- Credentials rotation policies;
- Privilege threat protection policies;
- Script distribution policies;
- User policies.

As advanced application policies são a base do least privilege, permitindo definir como aplicações devem ser executadas, bloqueadas, elevadas ou elevadas somente se necessário. As trust application policies permitem confiar em aplicações ou fontes específicas, como publisher signatures, URLs, compartilhamentos e instaladores aprovados.

## Trusted sources e UAC

Trusted sources são úteis para simplificar administração, mas devem ser utilizados com cuidado. Publisher signatures, URLs confiáveis, locais de rede aprovados e instaladores conhecidos podem reduzir a necessidade de políticas granulares. Porém, confiar em um publisher signature, por exemplo, também confere confiança a qualquer artefato assinado por essa entidade, o que exige uma análise cuidadosa e uma estratégia de governança.

No Windows, o UAC (User Account Control) desempenha papel central na elevação de privilégios. O EPM se integra a esse modelo para permitir elevação somente quando necessária e para garantir que usuários operem com contas padrão sempre que possível.

## Publisher certificate e boas práticas

Publisher certificates confirmam a identidade e a integridade de um aplicativo. Eles funcionam como um selo digital e podem ser usados como critério de matching para políticas. A confiança no certificado depende do armazenamento de autoridades certificadoras no endpoint. Para proteger essa confiança, recomenda-se que todos os usuários operem com contas padrão, concedendo elevação somente quando necessário e com base em papéis funcionais.

**Trecho ilegível na transcrição original.**
