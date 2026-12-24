# Guias de suporte de TI

Guias práticos de estudo e troubleshooting de José Idelfonso Xavier Firmino — motorista de ônibus em transição para tecnologia, Tecnólogo em Análise e Desenvolvimento de Sistemas pela UNISAN e em busca da primeira oportunidade em Suporte Técnico ou Infraestrutura de TI.

Este repositório reúne procedimentos para diagnosticar problemas comuns de usuários, computadores, impressoras e redes de forma organizada: entender o sintoma, isolar a causa, aplicar a correção, validar com o usuário e registrar o atendimento.

> Este é um repositório de documentação e estudo. Não há código para executar; basta ler os guias no GitHub.

## Guias completos passo a passo

Cada guia segue o mesmo formato: sintoma → causas prováveis → passo a passo → quando escalar.

- [Computador lento](computador-lento.md)
- [Notebook sem internet / Wi-Fi](sem-internet-wifi-notebook.md)
- [Impressora não imprime](impressora-nao-imprime.md)
- [Senha esquecida e primeiro acesso](primeiro-acesso-e-senha.md)
- [Tela azul e travamento](tela-azul-e-travamento.md)
- [Backup dos arquivos do usuário](backup-arquivos-usuario.md)

Os resumos rápidos por tema continuam abaixo, neste README.

## Tecnologias e ferramentas citadas

Windows · Windows Server · Microsoft 365 · Prompt de comando · Hardware · Impressoras · Redes de computadores · DHCP · DNS · TCP/IP · Markdown

## Metodologia de atendimento

1. **Entender o impacto** — quem foi afetado, desde quando, se o problema é constante ou intermitente e se algo mudou recentemente.
2. **Isolar o problema** — separar causa física, sistema operacional, aplicativo, conta do usuário e rede.
3. **Coletar evidências** — mensagens de erro, horário da falha, testes realizados e resultado de cada teste.
4. **Aplicar a correção** — começar pela ação mais simples e reversível, sem apagar dados ou alterar configurações sem necessidade.
5. **Validar com o usuário** — repetir a tarefa que falhava e confirmar que o serviço voltou ao normal.
6. **Registrar o chamado** — documentar sintoma, causa, solução, testes e qualquer acompanhamento necessário.

## Windows

### Computador lento ou travando

- Confirmar se o problema afeta um programa ou todo o sistema.
- Verificar espaço livre em disco, programas abertos e processos com alto consumo no Gerenciador de Tarefas.
- Reiniciar o computador quando houver atualizações pendentes ou muitos dias sem reinicialização.
- Conferir atualizações do Windows e dos drivers, principalmente vídeo, rede e chipset.
- Testar com outro usuário para separar problema de perfil de problema do equipamento.
- Registrar horário, programa envolvido e mensagens de erro antes de escalar.

### Programa não abre ou fecha sozinho

- Anotar a mensagem de erro completa e o momento em que ela aparece.
- Fechar e abrir o programa novamente; depois reiniciar o computador se o erro continuar.
- Verificar atualizações do aplicativo e do Windows.
- Testar em outro perfil de usuário e, quando possível, em outro computador.
- Não desinstalar ou apagar arquivos do usuário sem confirmar backup e autorização.

### Sem som, câmera ou microfone

- Confirmar o dispositivo selecionado nas configurações do Windows e do aplicativo da reunião.
- Testar volume, mudo físico, cabos e entrada correta.
- Verificar permissões de câmera e microfone para o aplicativo.
- Testar com outro aplicativo para separar falha do programa de falha do dispositivo.
- Atualizar ou reinstalar o driver somente depois dos testes básicos.

## Microsoft 365 e contas

### Outlook não envia ou não recebe e-mails

- Confirmar conexão com a internet e se o Outlook está em modo offline.
- Verificar se a conta pede nova autenticação ou troca de senha.
- Conferir caixa de saída, mensagens presas e tamanho dos anexos.
- Testar o acesso pelo Outlook na web para separar problema da conta de problema do aplicativo.
- Registrar remetente, destinatário, horário e mensagem de erro, sem expor conteúdo confidencial no chamado.

### Teams, OneDrive ou arquivos do Office

- Confirmar se o usuário está conectado com a conta correta.
- Verificar sincronização do OneDrive, espaço disponível e arquivos com erro.
- Testar abrir o documento pelo navegador para identificar se o problema está no arquivo, na conta ou no aplicativo instalado.
- Conferir permissões de compartilhamento antes de alterar acesso de outras pessoas.
- Nunca pedir a senha do usuário; orientar o próprio usuário a digitá-la nos canais oficiais.

### Senha e acesso

- Confirmar o endereço de e-mail e o sistema que está negando o acesso.
- Verificar bloqueio por tentativas, expiração de senha e autenticação multifator.
- Seguir o procedimento oficial de redefinição da empresa.
- Não solicitar senha, código de autenticação ou dados bancários por telefone, e-mail ou mensagem.

## Impressoras

### Não imprime

- Confirmar energia, papel, tampa fechada, toner/tinta e mensagens no painel.
- Verificar se a impressora correta está selecionada e se há documentos presos na fila.
- Cancelar apenas trabalhos com erro e testar uma página de teste.
- Conferir cabo USB ou conexão de rede e endereço IP da impressora.
- Reiniciar a impressora e o computador quando a fila continuar travada.
- Testar de outro computador para separar problema local de problema da impressora ou da rede.

### Impressão com qualidade ruim

- Verificar nível de toner/tinta e se o papel é adequado.
- Conferir manchas repetidas, falhas em faixas e desalinhamento.
- Executar limpeza ou calibração somente conforme o manual do equipamento.
- Registrar modelo, contador de páginas quando disponível e exemplo do defeito.

### Digitalização

- Confirmar se o scanner é reconhecido pelo Windows e pelo aplicativo usado.
- Verificar destino da digitalização, formato do arquivo e permissões da pasta.
- Testar uma digitalização simples antes de alterar configurações avançadas.
- Proteger documentos digitalizados com dados pessoais ou da empresa.

## Redes de computadores

### Sem internet

- Confirmar se o problema afeta um computador, um setor ou toda a empresa.
- Verificar cabo de rede, Wi-Fi selecionado, modo avião e luzes do equipamento.
- Conferir endereço IP, gateway e DNS recebidos.
- Testar acesso a um serviço interno e a um site externo para separar rede local de internet.
- Reiniciar somente o equipamento do usuário nos testes iniciais; não reiniciar equipamentos centrais sem autorização.

### DHCP, DNS e conectividade

- Endereço iniciado por `169.254` pode indicar falha para obter IP automaticamente.
- Comparar IP, máscara, gateway e DNS com um computador que esteja funcionando.
- Usar testes básicos de conectividade para gateway, DNS e serviço de destino.
- Registrar resultados antes e depois de renovar a configuração de rede.
- Escalar com evidências quando vários usuários do mesmo setor forem afetados.

### Wi-Fi instável

- Confirmar distância do ponto de acesso, obstáculos e rede selecionada.
- Testar outro dispositivo no mesmo local e o mesmo dispositivo em outro local.
- Verificar se a falha acontece em horários específicos ou com muitos usuários conectados.
- Registrar local, horário, intensidade do sinal e mensagens de erro.

## Hardware e sistemas

### Computador não liga

- Confirmar tomada, fonte, cabo de energia, monitor e botão de ligar.
- Observar luzes, sons, ventoinhas e mensagens na tela.
- Desconectar periféricos não essenciais e testar novamente.
- Não abrir equipamentos sem autorização, ferramenta adequada e procedimento de segurança.

### Memória, armazenamento e desempenho

- Registrar travamentos, telas de erro e programas envolvidos.
- Verificar espaço em disco e alertas de saúde do armazenamento.
- Usar diagnósticos oficiais do fabricante quando disponíveis.
- Fazer backup antes de qualquer formatação, troca de disco ou reinstalação.

## Registro de chamados

Um bom registro deve conter:

- **Usuário e local:** quem relatou e onde o problema acontece.
- **Sintoma:** o que o usuário tentou fazer e o que aconteceu.
- **Impacto e urgência:** quantas pessoas foram afetadas e se o trabalho parou.
- **Evidências:** mensagens de erro, horários, testes e resultados.
- **Causa provável ou confirmada:** separar fato observado de hipótese.
- **Solução aplicada:** ações realizadas, sem registrar senhas ou dados sensíveis.
- **Validação:** confirmação do usuário de que o serviço voltou a funcionar.
- **Próximo passo:** acompanhamento, troca de equipamento ou escalonamento, quando necessário.

## Segurança no atendimento

- Confirmar a identidade do solicitante pelos canais oficiais.
- Nunca pedir senha, código de autenticação, cartão ou Pix para resolver um chamado.
- Não instalar programas de acesso remoto fora do procedimento autorizado.
- Não copiar dados pessoais ou da empresa para dispositivos particulares.
- Desconfiar de urgência excessiva, links desconhecidos e pedidos fora do processo oficial.

## Autor

José Idelfonso Xavier Firmino — motorista de ônibus em transição para tecnologia.

- Portfólio: https://josefirmino6637-bit.github.io/meu-primeiro-projeto-web/
- LinkedIn: https://www.linkedin.com/in/jose-firmino-157981337
- GitHub: https://github.com/josefirmino6637-bit
