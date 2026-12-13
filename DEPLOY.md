# DCS Sorteios — servidor

Node.js 22+; sem dependências externas. Use uma única instância, armazenamento persistente e proxy reverso HTTPS com limite de tentativas de autenticação. Não exponha a porta HTTP diretamente na internet.

Configure no ambiente privado do servidor:
- `ADMIN_PASSWORD`: senha forte, aleatória, com pelo menos 16 caracteres.
- `EXCLUDED_NAMES`: nomes excluídos previamente, separados por ponto e vírgula. Nunca coloque valores reais no GitHub.
- `DATA_FILE`: caminho privado para dados persistentes.
- `HOST`: padrão 127.0.0.1; `PORT`: padrão 8080.

Inicie com `node server.js`. A página pública é `/`, a administração é `/admin` (usuário `admin`). A página pública informa que apenas elegíveis concorrem, exibe contagens e ganhadores. Informe os critérios antes do evento e disponibilize consulta individual de elegibilidade pela organização. A comparação aproximada pode gerar falsos positivos; confira os nomes antes de sortear.

Não publique a pasta data nem arquivos de ambiente. O GitHub Pages não executa Node.js. O site antigo ficará indisponível até configuração do servidor. A versão anterior pode continuar acessível no histórico público do repositório. Não reutilize os valores reais como exemplo ou código. Faça backup do arquivo de dados e mantenha a configuração de elegibilidade estável durante o evento.
