Versionamento de código
- Sistemas de controle de versão:
Controlam as versões de um arquivo ao longo do tempo.

Registram o histórico completo de atualizações.

Gerenciam quem alterou, quando alterou e o que foi alterado (metadados).

Proporcionam organização, controle e segurança (rastreabilidade).

Modelos de Arquitetura:

VCS Centralizado (CVCS): Depende de um servidor central único para armazenar o histórico. Exemplos: CVS, Subversion (SVN).

VCS Distribuído (DVCS): Cada usuário possui uma cópia completa do repositório. Exemplos: Git, Mercurial.

- DVCS (Sistema Distribuído):
Clone completo: O usuário baixa todo o histórico de versões, não apenas a última foto dos arquivos.

Backup nativo: Cada cópia local funciona como um backup completo do servidor.

Fluxo flexível: Permite múltiplos fluxos de trabalho (Gitflow, GitHub Flow).

Offline: Possibilidade de commitar e visualizar o histórico sem conexão à rede.

Fiz os ajustes solicitados, corrigindo os erros de digitação (como "exixtente", "amned", "cloe"), padronizando a nomenclatura e adicionando as informações técnicas que faltavam para tornar o guia mais completo e preciso.

Versionamento de código
- Sistemas de controle de versão:
Controlam as versões de um arquivo ao longo do tempo.

Registram o histórico completo de atualizações.

Gerenciam quem alterou, quando alterou e o que foi alterado (metadados).

Proporcionam organização, controle e segurança (rastreabilidade).

Modelos de Arquitetura:

VCS Centralizado (CVCS): Depende de um servidor central único para armazenar o histórico. Exemplos: CVS, Subversion (SVN).

VCS Distribuído (DVCS): Cada usuário possui uma cópia completa do repositório. Exemplos: Git, Mercurial.

- DVCS (Sistema Distribuído):
Clone completo: O usuário baixa todo o histórico de versões, não apenas a última foto dos arquivos.

Backup nativo: Cada cópia local funciona como um backup completo do servidor.

Fluxo flexível: Permite múltiplos fluxos de trabalho (Gitflow, GitHub Flow).

Offline: Possibilidade de commitar e visualizar o histórico sem conexão à rede.

GIT:
Definição: Sistema de controle de versão distribuído, gratuito e Open Source.

Diferenciais: Ramificações (branching) e fusões (merging) extremamente eficientes, leves e rápidas.

Site oficial: https://git-scm.com/

Estados do arquivo no Git:
Modified: Alterado, mas ainda não preparado para commit.

Staged: Marcado para ser incluído no próximo commit.

Committed: Salvo de forma segura no banco de dados local.

Comandos e Fluxos:
Configuração Inicial:
git config --global user.name "Seu Nome": Define o nome do autor.

git config --global user.email "email@exemplo.com": Define o e-mail do autor.

git config --list: Lista as configurações atuais.

Obtendo um Repositório:
Novo repositório: git init (Transforma um diretório local em um repositório Git).

Clonagem: * git clone URL: Clona um repositório existente.

git clone URL nome-diretorio: Clona em uma pasta com nome específico.

git clone URL --branch feature-1 --single-branch: Clona apenas uma branch específica.

Comandos de Operação Diária:
git status: Mostra o estado atual (arquivos modificados, preparados ou não rastreados).

git add .: Adiciona todos os arquivos modificados para a área de Staging.

git commit -m "mensagem": Grava as alterações no repositório local.

git commit --amend -m "nova mensagem": Altera a mensagem do último commit ou adiciona esquecimentos.

git log: Mostra o histórico de commits.

git log --oneline: Histórico resumido em uma linha por commit.

git reflog: Histórico detalhado de todas as movimentações do HEAD (útil para recuperar commits "perdidos").

Repositório Remoto:
git remote add origin URL: Vincula o repositório local a um servidor remoto.

git remote -v: Lista os repositórios remotos configurados.

git push -u origin main: Envia os commits locais para o remoto e define a branch padrão.

git pull: Busca e mescla alterações do remoto no local.

git fetch: Apenas baixa as novidades do remoto, sem mesclar no seu código atual.

Desfazendo e Corrigindo Alterações:
Reset (Mover o ponteiro da branch):
git reset --soft [hash]: Volta o commit, mas mantém as alterações na área de Staging.

git reset --mixed [hash]: (Padrão) Volta o commit, mantém os arquivos alterados, mas fora do Staging.

git reset --hard [hash]: Apaga todas as alterações e volta exatamente ao estado do commit especificado (CUIDADO).

Restore e Revert:
git restore [arquivo]: Descarta alterações no diretório de trabalho (volta ao último estado salvo).

git restore --staged [arquivo]: Tira o arquivo da área de Staging (volta para Modified).

git revert [hash]: Cria um novo commit que desfaz as alterações de um commit antigo (forma segura de desfazer no remoto).

touch .gitkeep: Convenção para permitir que o Git rastreie uma pasta que, de outra forma, estaria vazia.

mkdir [nome]: Comando de terminal para criar um diretório.

rm -rf .git: Remove o versionamento Git da pasta (apaga todo o histórico local).