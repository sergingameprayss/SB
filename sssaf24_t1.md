Primeiramente eu parti para a ideia de tentar algumas coisas genericas e ver se havia uma relação de usuario correto ou usuario com a senha. Todavia sem sucesso nessa empreitada.

Depois tentei usar readelf, objectdump, etc, mas nenhum me indicou um caminho muito claro de onde seguir. 

Após isso instalei o 'gef' para o gdb e comecei a debuggar, coloquei breakpoints em labels diferntes e percebi que 'start.wrong' era onde dava errado a senha, ent comecei a analisar os endereços de memoria e registradores usados antes do pulo para essa label. Desta forma descobri alguns registradores chaves e os endereços onde estavam guardadas as mensagens. 
Pesquisando um pouco mais descobri que o 'rax' guarda o endereço de retorno das syscall, inclusive a de read retorna a quantia de bytes lidos, tal fato se confirmou ao usar o debugger para conferir o valor dos registradores.

Então por fim foi simples, sabia o bloco que determinava se era erro ou não, logo apenas analisei e descobri que o executavel pega o usuario digitado, e soma 5 a cada byte dele, a senha digitada deve ser uma string de mesmo tamanho porém com os valores de cada char acrescidos de 5.

Por exemplo: user: 0123, senha correta: 5678.
