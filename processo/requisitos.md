# Requisitos

Versão 1 do IvyPay: um gateway de pagamentos com qualidade profissional, funcionando em simulação, com Pix, cartão de crédito e mensalidade. O alvo foi confirmado com a pessoa em 2026-12-21 (Fase 0). A pessoa aprova esta lista, os pesos e a ordem antes da identidade visual, das telas e da spec.

**Estado:** proposta, aguardando aprovação.

## Termos

- **Empresa:** quem recebe pelo IvyPay. No início, a própria pessoa e empresas de teste.
- **Cliente:** quem paga a cobrança.
- **Provedor:** a instituição autorizada que movimenta o dinheiro. Nesta versão, só o ambiente de testes dele. A escolha fica para a spec.
- **Cobrança:** um pedido de pagamento de um valor, em reais.
- **Simulação:** todo pagamento usa o ambiente de testes do provedor, e nenhum real é movimentado.

## Regras que valem para todos os requisitos

- Valores em centavos, como números inteiros, em reais (BRL). Nunca ponto flutuante.
- Datas guardadas em UTC e mostradas no horário de Brasília.
- Nenhum dado real de cliente nesta versão, só dados de teste.
- Número, validade e código de segurança do cartão nunca passam pelos servidores do IvyPay nem aparecem em logs.
- Cada empresa vê e altera só o que é dela (R-01).
- Toda ação que cria cobrança ou move valor aceita uma chave de idempotência: o mesmo pedido repetido não cria nada novo.
- Toda tela mostra de forma visível que é um ambiente de testes.

## Lista

| ID | Requisito | Valor | Esforço | Risco | Prioridade proposta |
|---|---|---|---|---|---|
| | **Base** | | | | |
| R-01 | Isolar os dados de cada empresa | alto | M | alto | 1 |
| R-02 | Entrar no painel com e-mail e senha | alto | M | alto | 2 |
| R-03 | Gerar e revogar chaves de API | alto | P | alto | 3 |
| | **Pix** | | | | |
| R-04 | Criar uma cobrança | alto | M | alto | 4 |
| R-05 | Abrir a página de pagamento | alto | M | médio | 5 |
| R-06 | Pagar por Pix | alto | M | alto | 6 |
| R-07 | Registrar cada movimento no extrato | alto | M | alto | 7 |
| R-08 | Calcular a taxa por transação | médio | P | médio | 8 |
| R-09 | Avisar o sistema da empresa | alto | M | alto | 9 |
| R-10 | Conferir os pagamentos com o provedor | alto | M | alto | 10 |
| R-11 | Consultar as cobranças no painel | alto | M | baixo | 11 |
| | **Cartão** | | | | |
| R-12 | Pagar com cartão de crédito | alto | M | alto | 12 |
| R-13 | Estornar um pagamento | alto | M | alto | 13 |
| R-14 | Acompanhar contestações | médio | P | médio | 14 |
| | **Mensalidade** | | | | |
| R-15 | Criar um plano de mensalidade | alto | P | médio | 15 |
| R-16 | Assinar um plano | alto | M | alto | 16 |
| R-17 | Cobrar a mensalidade todo mês | alto | M | alto | 17 |
| R-18 | Tratar a mensalidade em atraso | alto | M | médio | 18 |

**Por que esta ordem:** a base vem primeiro porque o isolamento entre empresas e o acesso são caros de acrescentar depois. Depois vem o Pix de ponta a ponta, que já prova o mais difícil de um gateway: não cobrar duas vezes, não perder pagamento e registrar cada centavo. Cartão e mensalidade reaproveitam a cobrança, o extrato e os avisos construídos no Pix.

---

## R-01 · Isolar os dados de cada empresa

- **Necessidade:** "preciso que uma empresa nunca veja nem altere os dados de outra, para abrir o IvyPay a outras empresas sem refazer o sistema". Veio da pessoa na Fase 0.
- **História:** como empresa, quero que os meus dados fiquem separados dos das outras, para confiar no IvyPay.
- **Regras de negócio:**
  - Todo registro (cobrança, cliente, chave, plano, assinatura, movimento e aviso) pertence a exatamente uma empresa.
  - A empresa de cada pedido vem da sessão do painel ou da chave de API, nunca de um campo enviado no pedido.
  - Nesta versão, as empresas são criadas por quem administra o IvyPay, sem cadastro aberto.
- **Casos de erro:**
  - Pedido de um recurso de outra empresa: resposta "não encontrado" (404), sem revelar que o recurso existe.
  - Pedido sem empresa identificada: recusado (401).
- **Critérios de sucesso:**
  - [ ] Com duas empresas de teste, A não lista, não lê, não altera e não apaga nenhum recurso de B, pela API e pelo painel. Há um teste automatizado para cada tipo de recurso.
  - [ ] Pedir um recurso de B com a credencial de A devolve a mesma resposta 404 de um identificador que não existe.
  - [ ] Um campo de empresa enviado no corpo do pedido é ignorado.
- **Dependências:** nenhuma.
- **Telas:** sem tela própria.
- **Peso:**
  - Valor alto: é a base para vender o IvyPay a outras empresas.
  - Esforço M: atravessa todo o modelo de dados.
  - Risco alto: um vazamento entre empresas é o pior defeito possível num gateway.
- **Premissas:** uma pessoa por empresa nesta versão. Confirmar na aprovação.
- **Prioridade proposta:** 1, porque é difícil acrescentar depois.
- **Fora do escopo:** várias pessoas por empresa com permissões diferentes e o cadastro aberto de empresas.

## R-02 · Entrar no painel com e-mail e senha

- **Necessidade:** "preciso entrar no painel com segurança para ver e gerir as cobranças da minha empresa". Hipótese do Product, ligada ao painel pedido na Fase 0.
- **História:** como empresa, quero entrar no painel com e-mail e senha, para acompanhar os meus recebimentos.
- **Regras de negócio:**
  - Senha com no mínimo 12 caracteres.
  - A senha é guardada só como hash forte. O algoritmo fica para a spec.
  - A sessão expira depois de 30 minutos sem uso e de 12 horas no total. Sair encerra a sessão na hora.
  - Cinco tentativas erradas seguidas bloqueiam o acesso por 15 minutos.
- **Casos de erro:**
  - E-mail ou senha errados: a mensagem "E-mail ou senha incorretos", sem dizer qual dos dois.
  - Acesso bloqueado: mensagem com o tempo que falta.
  - Sessão expirada: volta para a tela de entrada e, depois de entrar, para a página em que a pessoa estava.
- **Critérios de sucesso:**
  - [ ] Com os dados certos, a pessoa chega ao painel. Com os errados, vê a mensagem única, igual para e-mail inexistente e senha errada.
  - [ ] A sexta tentativa em 15 minutos é recusada mesmo com a senha certa.
  - [ ] Depois de 30 minutos sem uso, a próxima ação pede para entrar de novo.
  - [ ] A senha não aparece em texto no banco, nos logs nem nas respostas.
- **Dependências:** R-01.
- **Telas:** Entrar.
- **Peso:**
  - Valor alto: sem acesso não há painel.
  - Esforço M.
  - Risco alto: é a porta de entrada.
- **Premissas:** quem administra cria e redefine as senhas nesta versão.
- **Prioridade proposta:** 2.
- **Fora do escopo:** recuperar a senha por e-mail, segundo fator de autenticação e login social. O segundo fator volta como requisito antes do dinheiro real.

## R-03 · Gerar e revogar chaves de API

- **Necessidade:** "o sistema da minha empresa, como o IvyBanking, precisa criar cobranças sem ninguém no painel".
- **História:** como empresa, quero gerar uma chave de API, para integrar o meu sistema ao IvyPay.
- **Regras de negócio:**
  - Toda chave desta versão é de teste e começa com `ivy_test_`.
  - A chave aparece uma única vez, na criação. Depois, o painel mostra só o início, a data de criação e o último uso.
  - A chave é guardada só como hash.
  - Até duas chaves ativas por empresa, para trocar uma pela outra sem parar o sistema.
  - Revogar tem efeito imediato.
- **Casos de erro:**
  - Chave ausente, inválida ou revogada: recusada (401), sem dizer qual dos três.
  - Pedido de uma terceira chave ativa: recusado, com a orientação de revogar uma antes.
- **Critérios de sucesso:**
  - [ ] Uma chave nova autentica pedidos da própria empresa e de nenhuma outra.
  - [ ] Depois de revogada, o próximo pedido com ela recebe 401.
  - [ ] A chave completa não aparece no banco, nos logs nem em nenhuma tela depois da criação.
- **Dependências:** R-01, R-02.
- **Telas:** Configurações · chaves de API.
- **Peso:**
  - Valor alto: é como o IvyBanking vai usar o IvyPay.
  - Esforço P.
  - Risco alto: uma chave vazada permite criar cobranças em nome da empresa.
- **Premissas:** uma chave dá acesso a tudo da empresa.
- **Prioridade proposta:** 3.
- **Fora do escopo:** chaves de produção (`ivy_live_`) e permissões diferentes por chave.

## R-04 · Criar uma cobrança

- **Necessidade:** "preciso cobrar um valor de um cliente, pelo meu sistema ou pelo painel, escolhendo como ele pode pagar".
- **História:** como empresa, quero criar uma cobrança e receber um link de pagamento, para enviar ao meu cliente.
- **Regras de negócio:**
  - Valor entre R$ 1,00 e R$ 10.000,00, o limite desta fase de simulação.
  - Descrição obrigatória, com até 140 caracteres.
  - Meios aceitos: Pix, cartão ou os dois. Pelo menos um.
  - Validade padrão de 3 dias, no máximo 30.
  - Dados do cliente: nome obrigatório. E-mail e CPF ou CNPJ opcionais, e o documento, quando vier, tem o dígito verificador conferido.
  - Pela API, a chave de idempotência é obrigatória. A mesma chave com o mesmo conteúdo devolve a cobrança já criada. A mesma chave com conteúdo diferente é recusada.
  - Cada cobrança ganha um link único que não se adivinha.
  - Estados: aguardando pagamento → paga, expirada ou cancelada. Uma cobrança paga pode depois ser estornada (R-13) ou entrar em contestação (R-14).
  - A empresa pode cancelar uma cobrança só enquanto ela aguarda pagamento.
- **Casos de erro:**
  - Valor fora do limite, descrição vazia, nenhum meio escolhido ou documento inválido: recusado (422), com o campo e o motivo.
  - Chave de idempotência repetida com outro conteúdo: recusado (409).
  - Cancelar uma cobrança que não está aguardando: recusado (409), com o estado atual.
- **Critérios de sucesso:**
  - [ ] Uma cobrança válida, criada pela API ou pelo painel, fica "aguardando pagamento" e devolve o link.
  - [ ] O mesmo pedido enviado 10 vezes com a mesma chave de idempotência cria uma cobrança só.
  - [ ] Cada regra de validação tem um teste que mostra a recusa com o campo e o motivo.
  - [ ] Depois da validade, a cobrança passa para "expirada" e não pode mais ser paga.
- **Dependências:** R-01, R-03.
- **Telas:** Nova cobrança.
- **Peso:**
  - Valor alto: é o centro do produto.
  - Esforço M.
  - Risco alto: uma cobrança duplicada chega ao bolso do cliente.
- **Premissas:** o limite de R$ 10.000,00 e a validade padrão de 3 dias são propostas. Confirmar na aprovação.
- **Prioridade proposta:** 4.
- **Fora do escopo:** boleto, parcelamento, cobrança com vários itens e envio do link por e-mail ou SMS.

## R-05 · Abrir a página de pagamento

- **Necessidade:** "meu cliente precisa abrir o link e pagar sem criar conta, de forma simples e confiável".
- **História:** como cliente, quero abrir o link e ver o que estou pagando, para escolher como pagar.
- **Regras de negócio:**
  - A página mostra o nome da empresa, a descrição, o valor, a validade e os meios aceitos.
  - O cliente não precisa criar conta.
  - Uma cobrança paga, expirada ou cancelada mostra o estado e não permite pagar.
  - A página funciona primeiro no celular e se adapta ao computador.
- **Casos de erro:**
  - Link que não existe: página "Cobrança não encontrada", sem dizer se o link existiu.
  - Provedor fora do ar: mensagem para tentar de novo em instantes, sem criar pagamento.
- **Critérios de sucesso:**
  - [ ] O link de uma cobrança aguardando mostra os dados corretos e só os meios aceitos.
  - [ ] Os links de cobranças pagas, expiradas ou canceladas mostram o estado, sem opção de pagar.
  - [ ] A página atende às WCAG 2.2 nível AA no celular e no computador.
- **Dependências:** R-04.
- **Telas:** Pagamento · escolher o meio; Pagamento · concluído; Pagamento · indisponível.
- **Peso:**
  - Valor alto: é o que o cliente final vê.
  - Esforço M.
  - Risco médio: página pública, exposta a qualquer pessoa com o link.
- **Premissas:** a página leva a identidade do IvyPay, sem a marca de cada empresa.
- **Prioridade proposta:** 5.
- **Fora do escopo:** página com a marca da empresa, idiomas além do português e domínio próprio por empresa.

## R-06 · Pagar por Pix

- **Necessidade:** "meu cliente quer pagar por Pix e ver na hora que deu certo".
- **História:** como cliente, quero pagar com o QR Code ou o Pix copia e cola, para concluir a compra na hora.
- **Regras de negócio:**
  - O QR Code e o código copia e cola vêm do provedor e valem até o fim da validade da cobrança.
  - O pagamento só é confirmado pelo aviso do provedor, com a assinatura conferida, ou pela conferência do R-10. Nunca pelo navegador do cliente.
  - Um aviso repetido do provedor não registra o pagamento de novo.
  - Valor pago diferente do cobrado: a cobrança não muda para paga, e a divergência aparece no painel.
- **Casos de erro:**
  - Aviso com assinatura inválida: descartado sem mudar nada e registrado como alerta.
  - Pagamento confirmado depois de a cobrança expirar ou ser cancelada: registrado, marcado para devolução e mostrado no painel.
  - Provedor não gera o QR Code: mensagem para tentar de novo, e a cobrança continua aguardando.
- **Critérios de sucesso:**
  - [ ] Um Pix pago no ambiente de testes deixa a cobrança "paga", e a página do cliente mostra a confirmação em até 5 segundos depois do aviso do provedor.
  - [ ] O mesmo aviso recebido 10 vezes gera um pagamento só e um movimento só no extrato.
  - [ ] Um aviso com assinatura inválida não muda nenhum dado.
- **Dependências:** R-05.
- **Telas:** Pagamento · Pix.
- **Peso:**
  - Valor alto: é o primeiro meio de pagamento.
  - Esforço M.
  - Risco alto: confirmar um pagamento que não aconteceu é perda direta.
- **Premissas:** existe um provedor com ambiente de testes gratuito para Pix, com avisos assinados. Confirmar na Fase 1, ao comparar os provedores.
- **Prioridade proposta:** 6.
- **Fora do escopo:** Pix Automático, Pix por aproximação e devolução pedida pelo cliente.

## R-07 · Registrar cada movimento no extrato

- **Necessidade:** "preciso saber, centavo por centavo, quanto recebi, quanto paguei de taxa e quanto tenho".
- **História:** como empresa, quero um extrato com cada movimento, para conferir os meus recebimentos.
- **Regras de negócio:**
  - Cada movimento é registrado em partidas dobradas: os lançamentos de cada movimento somam zero.
  - Um lançamento nunca é alterado nem apagado. Uma correção é um lançamento novo.
  - Cada pagamento gera o valor bruto, a taxa do IvyPay (R-08) e o valor líquido da empresa.
  - O saldo da empresa é a soma dos seus lançamentos.
- **Casos de erro:**
  - Tentativa de alterar ou apagar um lançamento: recusada e registrada como alerta.
  - Um movimento cujos lançamentos não somam zero não é gravado, e nada do movimento é registrado.
- **Critérios de sucesso:**
  - [ ] Depois de qualquer bateria de testes, a soma de todos os lançamentos do sistema é zero.
  - [ ] O saldo de cada empresa é igual ao total das cobranças pagas, menos as taxas, os estornos e as contestações perdidas.
  - [ ] Nenhum caminho do sistema consegue alterar ou apagar um lançamento.
- **Dependências:** R-06.
- **Telas:** Extrato.
- **Peso:**
  - Valor alto: é a prova de que nenhum centavo se perde.
  - Esforço M.
  - Risco alto: um erro de contabilidade aparece só muito depois.
- **Premissas:** o custo cobrado pelo provedor ainda não entra no extrato da empresa, porque não existe em simulação.
- **Prioridade proposta:** 7.
- **Fora do escopo:** repasse do saldo para a conta bancária da empresa, que exige dinheiro real, e exportação para contabilidade.

## R-08 · Calcular a taxa por transação

- **Necessidade:** "preciso mostrar às empresas quanto o IvyPay cobra em cada pagamento, com taxas menores que as dos concorrentes".
- **História:** como empresa, quero ver a taxa de cada pagamento, para saber quanto recebo de fato.
- **Regras de negócio:**
  - Cada empresa tem uma tabela de taxas por meio de pagamento: um percentual mais um valor fixo.
  - Os valores de exemplo desta fase são definidos pela pessoa antes da construção.
  - A taxa é arredondada para o centavo, com a metade arredondada para cima, e nunca passa do valor pago.
  - A taxa fica gravada no momento do pagamento. Mudar a tabela depois não muda pagamentos antigos.
- **Casos de erro:**
  - Empresa sem tabela de taxas: a cobrança não é criada, e o painel avisa quem administra.
- **Critérios de sucesso:**
  - [ ] Para cada meio, a taxa calculada confere com uma tabela de casos que inclui os limites de arredondamento.
  - [ ] Mudar a tabela não altera a taxa de nenhum pagamento já registrado.
- **Dependências:** R-07.
- **Telas:** Cobrança · detalhe; Extrato.
- **Peso:**
  - Valor médio: a taxa só é cobrada de verdade com dinheiro real.
  - Esforço P.
  - Risco médio: erro de arredondamento se acumula.
- **Premissas:** taxa simples, sem faixas por volume.
- **Prioridade proposta:** 8.
- **Fora do escopo:** cobrar a taxa de verdade, nota fiscal e taxas por faixa de volume.

## R-09 · Avisar o sistema da empresa

- **Necessidade:** "meu sistema precisa saber na hora quando um pagamento muda de estado, sem ficar perguntando".
- **História:** como empresa, quero receber um aviso automático a cada mudança, para liberar o pedido do meu cliente.
- **Regras de negócio:**
  - A empresa cadastra um endereço `https` para receber os avisos.
  - Eventos: cobrança paga, expirada, cancelada e estornada; contestação aberta e encerrada; mensalidade cobrada e em atraso; assinatura cancelada.
  - Cada aviso é assinado com um segredo da empresa e leva a data e hora do envio, para a empresa confirmar que veio do IvyPay.
  - Cada evento tem um identificador único, para a empresa descartar repetições.
  - Sem confirmação, o aviso é reenviado em 1 minuto, 5 minutos, 30 minutos, 2 horas, 6 horas e 24 horas.
  - O painel mostra cada entrega com o resultado e permite reenviar.
- **Casos de erro:**
  - Endereço sem `https`, ou que aponta para a rede interna ou para endereços privados: recusado no cadastro e de novo no envio.
  - Sistema da empresa fora do ar: segue o calendário de reenvio. Depois da última tentativa, a entrega fica "falhou" no painel.
  - Resposta lenta: a tentativa termina depois de 10 segundos e conta como falha.
- **Critérios de sucesso:**
  - [ ] Um aviso de pagamento chega ao endereço da empresa com uma assinatura que confere.
  - [ ] Com o endereço fora do ar, o aviso segue o calendário e termina como "falhou" no painel. Reenviar pelo painel funciona.
  - [ ] Endereços da rede interna e privados são recusados no cadastro e no envio.
- **Dependências:** R-06.
- **Telas:** Configurações · avisos; Avisos · entregas.
- **Peso:**
  - Valor alto: é o que liga o IvyPay ao IvyBanking.
  - Esforço M.
  - Risco alto: o IvyPay acessa um endereço informado por fora, o que é uma área sensível.
- **Premissas:** um endereço por empresa.
- **Prioridade proposta:** 9.
- **Fora do escopo:** vários endereços por empresa e escolher quais eventos receber.

## R-10 · Conferir os pagamentos com o provedor

- **Necessidade:** "não posso perder um pagamento só porque o aviso do provedor não chegou".
- **História:** como empresa, quero que o IvyPay confira os pagamentos com o provedor, para nenhum pagamento ficar sem registro.
- **Regras de negócio:**
  - A cada 15 minutos, o IvyPay consulta no provedor as cobranças que aguardam pagamento há mais de 10 minutos.
  - Pago no provedor e não no IvyPay: o pagamento é aplicado como no R-06.
  - Pago no IvyPay e não no provedor: alerta para quem administra, sem mudar nada sozinho.
  - Aviso e conferência ao mesmo tempo não registram o pagamento duas vezes.
- **Casos de erro:**
  - Provedor fora do ar: a conferência é tentada de novo no ciclo seguinte e registra a falha.
- **Critérios de sucesso:**
  - [ ] Com os avisos do provedor bloqueados, um Pix pago aparece como pago em até 30 minutos.
  - [ ] Aviso e conferência processados ao mesmo tempo geram um pagamento só e um movimento só no extrato.
  - [ ] Uma divergência que o IvyPay não corrige sozinho aparece como alerta para quem administra.
- **Dependências:** R-06, R-07.
- **Telas:** sem tela própria. Os alertas aparecem para quem administra.
- **Peso:**
  - Valor alto: garante o "não perder pagamento" do alvo.
  - Esforço M.
  - Risco alto: concorrência entre aviso e conferência.
- **Premissas:** o provedor oferece consulta do estado de uma cobrança no ambiente de testes.
- **Prioridade proposta:** 10.
- **Fora do escopo:** conferência do extrato completo do provedor, que depende de dinheiro real.

## R-11 · Consultar as cobranças no painel

- **Necessidade:** "preciso ver o que recebi, o que está pendente e o que deu problema, sem ir ao banco de dados".
- **História:** como empresa, quero listar e abrir as minhas cobranças, para acompanhar os recebimentos.
- **Regras de negócio:**
  - Lista com 20 cobranças por página, das mais recentes para as mais antigas.
  - Filtros por estado, meio de pagamento e período. Busca pela descrição, pelo nome do cliente ou pelo identificador.
  - No topo, o total recebido e o total pendente no período escolhido.
  - O detalhe mostra a linha do tempo da cobrança (criada, paga, avisos enviados), a taxa, o valor líquido e o link de pagamento para copiar.
  - O painel permite criar (R-04) e cancelar cobranças.
- **Casos de erro:**
  - Nenhuma cobrança: estado vazio com o botão "Criar cobrança".
  - Busca sem resultado: mensagem com a opção de limpar os filtros.
  - Falha ao carregar: mensagem com a opção de tentar de novo.
- **Critérios de sucesso:**
  - [ ] Com 45 cobranças, a lista mostra 3 páginas na ordem certa, e cada filtro devolve só o que corresponde a ele.
  - [ ] Os totais do topo conferem com a soma das cobranças do período.
  - [ ] Os estados vazio, carregando, erro e sem resultado seguem as telas aprovadas.
- **Dependências:** R-04, R-08.
- **Telas:** Início; Cobranças · lista; Cobrança · detalhe.
- **Peso:**
  - Valor alto: é o painel pedido.
  - Esforço M.
  - Risco baixo: só leitura, protegida pelo R-01.
- **Premissas:** nenhuma.
- **Prioridade proposta:** 11.
- **Fora do escopo:** gráficos, relatórios e exportação para planilha.

## R-12 · Pagar com cartão de crédito

- **Necessidade:** "meu cliente quer pagar com cartão, e eu não posso correr o risco de guardar dados de cartão".
- **História:** como cliente, quero pagar com cartão de crédito, para usar o meio que já uso.
- **Regras de negócio:**
  - O cliente digita os dados num campo seguro do provedor, e o IvyPay recebe só um código que representa o cartão.
  - Pagamento à vista, em uma parcela, com captura imediata.
  - Quando o provedor pede a autenticação do banco do cliente (3-D Secure), a página conduz o cliente por ela.
  - Aprovado: a cobrança fica paga. Recusado: a cobrança continua aguardando, e o cliente pode tentar outro cartão.
  - Três recusas na mesma cobrança em 1 hora bloqueiam o pagamento com cartão dela por 1 hora, para impedir o teste de cartões roubados.
  - Um clique repetido no botão de pagar não gera duas cobranças no cartão.
- **Casos de erro:**
  - Cartão recusado: "Pagamento recusado. Tente outro cartão ou outro meio.", sem mostrar o motivo do banco.
  - Autenticação do banco não concluída: o pagamento não acontece, e o cliente pode tentar de novo.
  - Bloqueio por recusas: mensagem com o tempo que falta e a opção de pagar por Pix, se aceito.
- **Critérios de sucesso:**
  - [ ] Nenhum pedido recebido pelo IvyPay e nenhum log contém número, validade ou código de segurança de cartão, conferido por teste automatizado.
  - [ ] O cartão de teste aprovado deixa a cobrança paga. O recusado mantém a cobrança aguardando, com a mensagem.
  - [ ] Dois cliques seguidos geram um pagamento só no provedor.
- **Dependências:** R-05, R-07.
- **Telas:** Pagamento · cartão.
- **Peso:**
  - Valor alto: foi escolhido pela pessoa para a primeira versão.
  - Esforço M.
  - Risco alto: dados de cartão e fraude.
- **Premissas:** o provedor oferece ambiente de testes gratuito com campo seguro e cartões de teste. Confirmar na Fase 1.
- **Prioridade proposta:** 12.
- **Fora do escopo:** parcelamento, débito, carteiras digitais e salvar o cartão para compras avulsas.

## R-13 · Estornar um pagamento

- **Necessidade:** "preciso devolver dinheiro ao cliente quando um pedido é cancelado".
- **História:** como empresa, quero estornar um pagamento no todo ou em parte, para devolver o valor ao cliente.
- **Regras de negócio:**
  - Só cobranças pagas, até 90 dias depois do pagamento.
  - Estorno total ou parcial. A soma dos estornos nunca passa do valor pago.
  - Pix é devolvido por Pix, e cartão é estornado no cartão.
  - Cada estorno gera lançamentos no extrato e um aviso para a empresa.
  - Um estorno que o provedor não confirma fica "pendente" e é tentado de novo, sem duplicar.
- **Casos de erro:**
  - Valor maior que o disponível para estorno: recusado (422), mostrando o disponível.
  - Prazo encerrado: recusado (422).
  - Provedor fora do ar: estorno pendente, mostrado no painel.
- **Critérios de sucesso:**
  - [ ] Um estorno total e um parcial, em Pix e em cartão, aparecem no provedor de testes e no extrato com os valores certos.
  - [ ] Um estorno que passaria do valor pago é recusado.
  - [ ] Um estorno pedido duas vezes com a mesma chave de idempotência acontece uma vez só.
- **Dependências:** R-06, R-07, R-12.
- **Telas:** Cobrança · detalhe (ação de estornar).
- **Peso:**
  - Valor alto: toda empresa precisa devolver dinheiro um dia.
  - Esforço M.
  - Risco alto: devolver a mais é perda direta.
- **Premissas:** a taxa do IvyPay não é devolvida à empresa no estorno. Decisão da pessoa na aprovação.
- **Prioridade proposta:** 13.
- **Fora do escopo:** estorno pedido pelo próprio cliente e estorno em lote.

## R-14 · Acompanhar contestações

- **Necessidade:** "quando um cliente contesta uma compra no cartão, preciso saber, porque o valor sai do meu saldo".
- **História:** como empresa, quero ver as contestações e o prazo de cada uma, para acompanhar o resultado.
- **Regras de negócio:**
  - Uma contestação vem do provedor, com o aviso assinado.
  - Ao abrir, o valor contestado fica bloqueado no extrato.
  - O resultado vindo do provedor atualiza o extrato: ganha devolve o valor ao saldo, perdida o retira.
  - A empresa recebe um aviso na abertura e no encerramento (R-09).
- **Casos de erro:**
  - Contestação de uma cobrança que o IvyPay não conhece: registrada como alerta para quem administra.
- **Critérios de sucesso:**
  - [ ] Uma contestação simulada bloqueia o valor no extrato e aparece no detalhe da cobrança com o prazo.
  - [ ] O resultado ganho e o perdido deixam o saldo com o valor certo.
- **Dependências:** R-12.
- **Telas:** Cobrança · detalhe (contestação).
- **Peso:**
  - Valor médio: a contestação é rara em simulação, mas o extrato precisa suportá-la.
  - Esforço P.
  - Risco médio.
- **Premissas:** o ambiente de testes do provedor permite simular contestações. Se não permitir, o teste usa um aviso simulado.
- **Prioridade proposta:** 14.
- **Fora do escopo:** enviar provas pelo painel para contestar.

## R-15 · Criar um plano de mensalidade

- **Necessidade:** "vendo serviços por mensalidade, com uma adesão no início, e preciso montar esses planos".
- **História:** como empresa, quero criar planos com mensalidade e adesão, para vender assinaturas.
- **Regras de negócio:**
  - O plano tem nome, valor mensal, valor de adesão opcional e os meios aceitos (Pix, cartão ou os dois).
  - Os limites de valor seguem o R-04.
  - Mudar o valor vale só para assinaturas novas.
  - Desativar um plano impede assinaturas novas e mantém as existentes.
- **Casos de erro:**
  - Valor inválido ou nenhum meio escolhido: recusado (422), com o campo e o motivo.
- **Critérios de sucesso:**
  - [ ] Um plano criado aparece no painel e pela API, com um link para assinar.
  - [ ] Mudar o valor de um plano não muda as assinaturas que já existem.
  - [ ] Um plano desativado recusa assinaturas novas.
- **Dependências:** R-04.
- **Telas:** Planos · lista; Plano · criar e editar.
- **Peso:**
  - Valor alto: é o modelo de receita da pessoa (adesão e mensalidade).
  - Esforço P.
  - Risco médio.
- **Premissas:** só mensalidade, sem outros períodos.
- **Prioridade proposta:** 15.
- **Fora do escopo:** períodos trimestrais ou anuais, período de teste grátis e cupons de desconto.

## R-16 · Assinar um plano

- **Necessidade:** "meu cliente precisa assinar o plano e pagar a adesão e a primeira mensalidade de uma vez".
- **História:** como cliente, quero assinar um plano pelo link, para começar a usar o serviço.
- **Regras de negócio:**
  - O cliente assina pelo link do plano, ou a empresa cria a assinatura pela API.
  - A primeira cobrança junta a adesão e a primeira mensalidade, com os dois valores visíveis.
  - O dia da cobrança mensal é o dia da assinatura.
  - No cartão, o código do cartão fica guardado no provedor para as próximas mensalidades, com o consentimento do cliente mostrado na tela.
  - Estados da assinatura: aguardando o primeiro pagamento, ativa, em atraso e cancelada.
  - A empresa pode cancelar uma assinatura, e o cancelamento vale ao fim do período já pago.
- **Casos de erro:**
  - Primeira cobrança não paga até a validade: a assinatura é cancelada, sem cobrar nada.
  - Plano desativado: o link mostra que o plano não está disponível.
- **Critérios de sucesso:**
  - [ ] Pagar a primeira cobrança deixa a assinatura ativa, com a próxima data de cobrança certa.
  - [ ] Uma assinatura cancelada continua ativa até o fim do período pago e não gera nova cobrança.
  - [ ] A primeira cobrança mostra a adesão e a mensalidade separadas, e o total confere.
- **Dependências:** R-15, R-06, R-12.
- **Telas:** Pagamento · assinatura; Assinaturas · lista; Assinatura · detalhe.
- **Peso:**
  - Valor alto.
  - Esforço M.
  - Risco alto: cobrança automática no cartão exige consentimento claro.
- **Premissas:** o provedor permite guardar o cartão para cobranças futuras no ambiente de testes.
- **Prioridade proposta:** 16.
- **Fora do escopo:** troca de plano com cobrança proporcional e cancelamento pelo próprio cliente.

## R-17 · Cobrar a mensalidade todo mês

- **Necessidade:** "a mensalidade precisa ser cobrada sozinha, todo mês, sem eu lembrar".
- **História:** como empresa, quero que o IvyPay gere a cobrança de cada mês, para receber sem trabalho manual.
- **Regras de negócio:**
  - Uma rotina diária gera a cobrança de cada assinatura ativa no dia certo.
  - Assinatura feita nos dias 29, 30 ou 31: nos meses mais curtos, a cobrança cai no último dia do mês.
  - No cartão, a cobrança é feita automaticamente no cartão guardado.
  - No Pix, a cobrança é criada com validade de 5 dias, e a empresa recebe o aviso com o link para enviar ao cliente.
  - Cada assinatura tem no máximo uma cobrança por mês, mesmo que a rotina rode mais de uma vez.
- **Casos de erro:**
  - Rotina interrompida no meio: ao rodar de novo, completa só o que faltou.
- **Critérios de sucesso:**
  - [ ] Com o relógio simulado, uma assinatura gera exatamente 12 cobranças em 12 meses, nas datas certas, inclusive para assinaturas do dia 31.
  - [ ] Rodar a rotina duas vezes no mesmo dia não cria cobrança a mais.
  - [ ] No cartão aprovado, a mensalidade fica paga sem ação do cliente.
- **Dependências:** R-16, R-09.
- **Telas:** Assinatura · detalhe (histórico de cobranças).
- **Peso:**
  - Valor alto.
  - Esforço M.
  - Risco alto: cobrança automática repetida chega ao bolso do cliente.
- **Premissas:** quem avisa o cliente sobre o Pix do mês é o sistema da empresa, a partir do aviso do IvyPay.
- **Prioridade proposta:** 17.
- **Fora do escopo:** e-mail ou SMS do IvyPay para o cliente e o Pix Automático.

## R-18 · Tratar a mensalidade em atraso

- **Necessidade:** "preciso saber quem não pagou e parar de prestar o serviço depois de um tempo".
- **História:** como empresa, quero que o IvyPay trate os atrasos sozinho, para não cobrar manualmente.
- **Regras de negócio:**
  - Cartão recusado: novas tentativas 1, 3 e 5 dias depois.
  - Pix não pago até a validade, ou cartão recusado em todas as tentativas: a assinatura fica em atraso, e a empresa recebe um aviso.
  - Depois de 15 dias em atraso, a assinatura é cancelada automaticamente, e a empresa recebe um aviso.
  - Pagar a mensalidade em atraso antes do cancelamento reativa a assinatura.
- **Casos de erro:**
  - Pagamento que chega depois do cancelamento: registrado, marcado para devolução e mostrado no painel.
- **Critérios de sucesso:**
  - [ ] Com o relógio simulado, um cartão sempre recusado gera 3 novas tentativas nos dias certos, depois o atraso e, 15 dias depois, o cancelamento.
  - [ ] Pagar durante o atraso deixa a assinatura ativa de novo.
  - [ ] Cada mudança de estado gera um aviso para a empresa.
- **Dependências:** R-17.
- **Telas:** Assinaturas · lista (filtro de atraso); Assinatura · detalhe.
- **Peso:**
  - Valor alto.
  - Esforço M.
  - Risco médio.
- **Premissas:** os prazos de 1, 3 e 5 dias e os 15 dias até o cancelamento são propostas. Confirmar na aprovação.
- **Prioridade proposta:** 18.
- **Fora do escopo:** prazos diferentes por plano e cobrança de multa ou juros.

---

## Objetivo, sinais e métricas

- **Objetivo:** provar que o IvyPay processa Pix, cartão e mensalidade corretamente e com segurança, em simulação, a ponto de servir de base para uma empresa de verdade.
- **Sinais:** nenhuma cobrança duplicada nem pagamento perdido; o extrato fecha; o IvyBanking consegue se integrar só pela documentação.
- **Métricas:**
  - Zero divergências entre o extrato e o provedor de testes numa bateria de pelo menos 1.000 pagamentos simulados, com avisos repetidos e perdidos de propósito.
  - Confirmação do pagamento no painel em até 5 segundos depois do aviso do provedor, em 95% dos casos.
  - 100% dos avisos à empresa entregues ou mostrados como "falhou" no painel.

## Telas previstas

Para o Designer, depois da aprovação destes requisitos:

- **Painel da empresa:** Entrar; Início; Cobranças · lista; Cobrança · detalhe; Nova cobrança; Extrato; Planos · lista; Plano · criar e editar; Assinaturas · lista; Assinatura · detalhe; Configurações · chaves de API; Configurações · avisos; Avisos · entregas.
- **Cliente:** Pagamento · escolher o meio; Pagamento · Pix; Pagamento · cartão; Pagamento · assinatura; Pagamento · concluído; Pagamento · indisponível.

## Premissas gerais

| Premissa | Como confirmar |
|---|---|
| Existe um provedor com ambiente de testes gratuito para Pix, cartão com campo seguro, cartão guardado e avisos assinados | Comparar os provedores na Fase 1, antes da spec |
| O sistema será em Java, a linguagem do IvyBanking | Decisão técnica na spec, com a aprovação da pessoa |
| As telas são um site que funciona no celular e no computador | Confirmado na Fase 0 |
| A pessoa trabalha sem equipe, sem data marcada e com gasto extra zero | Suposição aceita na Fase 0 |

## Fora da versão 1

Dinheiro real e contratos com instituições financeiras; repasse do saldo para a conta da empresa; cadastro aberto de empresas e várias pessoas por empresa; boleto, parcelamento e débito; aplicativo de celular; integração com o IvyRisk; e-mail e SMS para o cliente; relatórios e exportação. Antes do dinheiro real, entram pelo menos: segundo fator de autenticação, chaves de produção, auditoria de segurança completa e a análise das regras do Banco Central.
