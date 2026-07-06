# Set Administration (Administração do Set)

Esta seção revisa como personalizar a interface e experiência do usuário final. O EPM oferece diferentes opções de notificações de usuário final dependendo do sistema operacional. Para Microsoft Windows, é possível escolher entre uma caixa de diálogo ou um balão de notificação. Para Apple Mac OS, apenas a caixa de diálogo é suportada. O EPM fornece uma variedade de diálogos de notificação pré-definidos que podem ser duplicados e customizados.

Cada diálogo de notificação pode ser totalmente customizado para atender requisitos empresariais, por exemplo, substituir o prompt padrão do Microsoft Windows user account control por um diálogo EPM customizado com mensagens e branding.

Recomenda-se estabelecer uma convenção de nomes para o display name para evitar confusão entre notificações customizadas e pré-definidas. Ao customizar notificações, é possível pré-visualizar as alterações em tempo real. Depois de configurar as notificações, anexe-as a policies aplicadas a aplicações e tarefas.

Agent commands são argumentos de linha de comando que podem ser executados no agente EPM instalado no endpoint. O agente inclui uma ferramenta CLI embutida para tarefas avançadas de administração. No Windows, o binário está disponível e pode ser executado a partir do CMD; todas as opções são case-sensitive.

No Mac OS, os comandos do agente são executados no terminal com o utilitário CyberArk EPM. No Linux, a CLI é chamada EPM CLI e está localizada por padrão em /opt/CyberArk/EPM/bin/EPM_CLI. Os parâmetros e switches variam entre OS; consulte a documentação online da CyberArk para a versão mais atualizada.

Coletar EPM log information ajuda em troubleshooting. O administrador pode coletar support info a partir do console para um ou mais endpoints, ou o usuário pode solicitar via linha de comando ou pelo ícone do sistema tray no Windows. Ao coletar suporte no Windows, marque todas as opções para coletar logs e trace em tempo real; o arquivo resultante é um zip que pode ser enviado para suporte.

No Mac OS, o suporte inclui logs CyberArk EPM, policies aplicadas e um resumo das 72 horas anteriores; há também opção de formulário de feedback. No Linux, o arquivo principal é EPM.log em /var/opt/CyberArk/EPM/log. Por padrão, os arquivos de suporte são protegidos por senha configurada em agent configuration (support info file password). Antes de enviar para o suporte, descripte o arquivo usando a senha ou desative a senha em agent configuration.

Ao revisar eventos dentro do vfagent.jasssrv.trace, termos específicos revelam ações aplicadas pelo agente. EPM fornece relatórios predefinidos (event reports, policy reports, endpoint reports, admin audit reports) que podem ser executados manualmente ou agendados e exportados em CSV.

Relatórios de policies incluem policy summary e unused policies; endpoints reports incluem lista de endpoints gerenciados e usuários nos grupos de administradores locais; admin activities report sumariza atividades administrativas realizadas no set.

Temas cobertos nesta lição: customização de diálogos de usuário final, ferramentas CLI do agente, coleta de support info e análise de logs, execução e criação de relatórios.

Esta lição e o curso de administração do Endpoint Privilege Manager concluem aqui. **Trecho ilegível na transcrição original.**
