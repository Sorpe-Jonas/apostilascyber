# Instalação e Remoção do Agente (Agent Install / Uninstall)

O responsável por distribuir o agente é o administrador de TI. Ao instalar o CyberArk EPM, um pequeno agente é instalado em cada máquina. Esse agente permite que o EPM monitore e controle a atividade do usuário e aplique regras de segurança. Mesmo que uma máquina não consiga conectar ao servidor EPM, um Immediate Enforcement Agent garante que policies sejam aplicadas imediatamente usando os dados já presentes naquele endpoint.

Para configurar, faça o download de um arquivo zip no console EPM que inclui um arquivo de configuração com informações específicas do EPM set. Para distribuição em rede, normalmente se usa um sistema de software distribution para automatizar a instalação.

O agente possui proteção de self-defense para impedir adulteração. Ninguém pode desativá-lo sem autorização apropriada. O agente usa um secure token que fornece permissão temporária para atualizar, modificar ou remover o agente de endpoints.

O EPM oferece diferentes métodos de deployment para Windows, macOS e Linux. No Windows existem duas opções principais: Regular agent (instala apenas o agente e espera conexão ao servidor para baixar políticas) e Immediate Enforcement Agent (inclui políticas no instalador e começa a aplicar imediatamente). No macOS e Linux o Immediate Enforcement não está disponível; o agente precisa conectar ao servidor após a instalação para obter políticas.

Normalmente, a instalação em Windows é feita automaticamente via software distribution, mas também pode ser manual (requer local admin). Cada EPM set fornece pacotes para Windows 32-bit, Windows 64-bit, macOS e Linux.

Ao usar cloning, lembre-se que cada endpoint precisa de um agent ID único. Antes de criar imagens, execute procedimentos de de-identificação (por exemplo, remover logs e o objeto de identificação do agente no registry do Windows).

Instalação manual no Windows (resumo): baixar pacote do console, extrair, executar .msi com privilégios admin, inserir installation key e mapear o arquivo de configuração, confirmar UAC quando solicitado, e finalizar. Também é possível instalar via msiexec com parâmetros de instalação (installation key, caminho do config file) ou por ferramentas de distribuição como SCCM, Intune, Jamf.

No macOS, instale via PKG ou .app contido no zip; será necessário aprovar extensões de sistema e rede para controle de network. Após instalação, ative e registre o agente no console por config file ou CLI (verifique status de ativação via CyberArk EPM CLI: exit code 0 = ativado).

No Linux, extraia o pacote e execute o comando de instalação apropriado; ative o agente e confirme que aparece no console.

Durante a instalação, um usuário administrativo interno chamado _CyberArk EPM é criado automaticamente; não exclua. A senha desse usuário é rotacionada automaticamente pelo agente. Se a política de senha local bloquear a criação do usuário (p.ex., requisitos de complexidade), ajuste a policy antes da instalação.

O self-defense do agente é ativado automaticamente, mas pode ser desabilitado em agent configuration. Para tarefas administrativas externas ao console (upgrade ou uninstall), é necessário gerar um secure token no console.

Upgrades podem ser feitos pelo console (upgrade por endpoint, múltiplos endpoints ou todos os agentes do set) ou manualmente com um novo instalador usando secure token. A partir de versões >= 25.4 é possível puxar support info e histórico de comandos do agente diretamente.

Desinstalação: todos os agentes podem ser desinstalados pelo console para todos os OS; este método não requer secure token.

Resumo e recursos adicionais: consulte a documentação online da CyberArk para detalhes de instalação, atualização e remoção.

Esta lição conclui aqui. **Trecho ilegível na transcrição original.**
