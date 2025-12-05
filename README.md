# 📊 Relatório de Integração - Mercado Livre

## 📅 Contexto do Projeto

### Sprint Intensiva (02/12 a 04/12/2025)
- **Tipo**: Sprint intensiva realizada em casa
- **Período**: 02/12 a 04/12/2025 (3 dias)
- **Primeiro Commit**: 03/12/2025 (05:16)
- **Último Commit**: 04/12/2025 (11:23)
- **Branch**: `feat/mercado-livre-cards`

### Contexto Prévio

Antes desta sprint, já havia sido realizada uma tentativa de integração com **Mercado Pago**, que foi posteriormente refatorada para usar a API do **Mercado Livre**. Durante o processo de desenvolvimento, foram enfrentadas diversas dificuldades e realizados estudos extensivos:

#### Trabalhos Realizados Anteriormente:
1. **Integração com Mercado Pago** (tentativa inicial)
   - Implementação inicial com Mercado Pago
   - Posteriormente refatorada para Mercado Livre

2. **Estudos das APIs do Mercado Livre**
   - Análise detalhada da documentação oficial
   - Estudo dos endpoints disponíveis
   - Entendimento do fluxo de autenticação OAuth
   - Compreensão do sistema de tokens (access_token e refresh_token)

3. **Criação da Aplicação no Mercado Livre**
   - Configuração da aplicação na conta do Mercado Livre
   - Obtenção de credenciais (client_id, client_secret)
   - Configuração de URLs de callback e webhooks

4. **Testes de API via Postman**
   - Testes extensivos de todos os endpoints necessários
   - Validação de estruturas de dados
   - Testes de autenticação e tokens

#### Dificuldades Enfrentadas (Antes da Sprint):

1. **Criação de Usuários de Teste via API**
   - Múltiplas tentativas de criação de usuários de teste
   - Dificuldades com a API de criação de usuários
   - Necessidade de entender o fluxo completo de autenticação

2. **Criação de Produtos de Teste via API**
   - Dificuldades na criação de produtos/anúncios via API
   - Muitas tentativas até conseguir criar produtos de teste
   - Entendimento da estrutura de dados necessária

3. **Entendimento dos Tokens**
   - Documentação do Mercado Livre sobre tokens não era totalmente clara
   - Necessário entender o ciclo de vida dos tokens
   - Compreensão da diferença entre access_token e refresh_token
   - Entendimento de quando e como renovar tokens

---

## 🎯 Objetivo da Sprint (02/12 a 04/12/2025)

Com base nos estudos e testes anteriores, a sprint intensiva focou em implementar a integração completa com o Mercado Livre:

1. Receber notificações de compras via webhook
2. Processar pagamentos automaticamente
3. Enviar mensagens automáticas para compradores com código de ativação
4. Permitir que usuários ativem planos usando código de compra
5. Gerenciar renovação automática de tokens de acesso
6. Refatorar código existente do Mercado Pago para Mercado Livre

---

## ✅ O Que Foi Feito na Sprint (02/12 a 04/12/2025)

### **Dia 02/12/2025**
- Início da sprint intensiva
- Planejamento e organização do trabalho
- Revisão dos estudos e testes anteriores
- Preparação do ambiente de desenvolvimento

### **Dia 03/12/2025**
**Commit 1 (05:16)**: `feat: adiciona integração com Mercado Livre e webhooks de pagamento`
- ✅ Refatoração do código do Mercado Pago para Mercado Livre
- ✅ Implementação do `MercadoLivreService` completo
- ✅ Criação do endpoint de webhook `/api/webhook/mercadolivre`
- ✅ Processamento de notificações (orders e payments)
- ✅ Busca de dados na API do Mercado Livre
- ✅ Extração de SKU dos pedidos
- ✅ Salvamento de compras no banco de dados
- ✅ Envio de mensagens automáticas para compradores

**Commit 2 (18:08)**: `feat: Implementa fluxo de validação de código de compra do Mercado Livre`
- ✅ Criação das migrations para `mercado_livre_compras` e `mercado_livre_planos`
- ✅ Criação dos Models `MercadoLivreCompra` e `MercadoLivrePlano`
- ✅ Implementação do método `validarCodigoCompra()` no service
- ✅ Criação do `AtivarPlanoController` com rotas GET/POST
- ✅ Criação da view `ativar-plano/create.blade.php`
- ✅ Integração com `UsuarioPlanoService` para ativação automática
- ✅ Redirecionamento para criação de card após validação

### **Dia 04/12/2025**
**Commit 3 (11:23)**: `feat: implementa renovação automática de tokens do Mercado Livre`
- ✅ Criação da migration `mercado_livre_tokens`
- ✅ Criação do Model `MercadoLivreToken` com métodos de validação
- ✅ Implementação do método `getValidAccessToken()` para renovação automática
- ✅ Implementação do método `renovarToken()` usando refresh_token
- ✅ Criação do comando artisan `mercadolivre:inicializar-tokens`
- ✅ Ajuste de timezone para America/Sao_Paulo
- ✅ Suporte a `MERCADO_LIVRE_REFRESH_TOKEN` no .env
- ✅ Documentação completa em `RENOVACAO_TOKEN_MERCADOLIVRE.md`
- ✅ Sistema de renovação automática quando token está próximo de expirar (menos de 5 minutos)

### **Resumo da Sprint**
- **3 commits** realizados
- **~2.100+ linhas de código** implementadas
- **10 arquivos criados**
- **4 arquivos modificados**
- **4 migrations** criadas
- **Sistema completo** de integração funcional

---

## 📦 Estrutura Implementada

### 1. **Models Criados**

#### `MercadoLivreCompra`
- Armazena compras recebidas do Mercado Livre
- Campos principais:
  - `order_id`: ID único do pedido
  - `status`: Status do pedido (paid, confirmed, etc)
  - `usado`: Flag se o código já foi usado
  - `sku`: SKU do produto comprado
  - `order_data`: JSON com dados completos do pedido
  - `usuario_plano_id`: ID do plano ativado (adicionado posteriormente)

#### `MercadoLivrePlano`
- Mapeia SKUs do Mercado Livre para planos do sistema
- Permite configurar qual plano será ativado para cada SKU
- Campos:
  - `plano_id`: ID do plano no sistema
  - `sku`: SKU do anúncio no Mercado Livre
  - `ativo`: Flag para habilitar/desabilitar mapeamento

#### `MercadoLivreToken`
- Gerencia tokens de acesso do Mercado Livre
- Implementa renovação automática
- Campos:
  - `user_id`: ID do vendedor (opcional, para múltiplos vendedores)
  - `access_token`: Token de acesso atual
  - `refresh_token`: Token para renovação
  - `expires_at`: Data de expiração

### 2. **Services**

#### `MercadoLivreService` (1.310 linhas)
Serviço principal que gerencia toda a integração:

**Métodos Principais:**
- `processarNotificacao()`: Processa webhooks recebidos
- `processarOrder()`: Processa notificações de pedidos
- `processarPayment()`: Processa notificações de pagamentos
- `buscarOrderNaAPI()`: Busca dados do pedido na API do ML
- `buscarCollectionNaAPI()`: Busca dados de pagamento na API
- `salvarCompra()`: Salva compra no banco de dados
- `enviarMensagemComprador()`: Envia mensagem automática com código
- `validarCodigoCompra()`: Valida código e ativa plano
- `getValidAccessToken()`: Obtém token válido (renova se necessário)
- `renovarToken()`: Renova token usando refresh_token
- `compraJaProcessada()`: Verifica duplicatas (evita reprocessamento)

**Funcionalidades:**
- ✅ Processamento de webhooks (orders e payments)
- ✅ Extração automática de SKU dos pedidos
- ✅ Envio de mensagens automáticas para compradores
- ✅ Validação de códigos de compra
- ✅ Ativação automática de planos
- ✅ Renovação automática de tokens
- ✅ Prevenção de duplicatas
- ✅ Cancelamento de planos quando compra é cancelada

### 3. **Controllers**

#### `PagamentoController`
- `webhookMercadoLivre()`: Endpoint para receber webhooks do ML
- Verifica duplicatas antes de processar
- Logs detalhados para debug

#### `AtivarPlanoController`
- `create()`: Exibe formulário de ativação
- `store()`: Processa validação do código
- Redireciona para criação de card após sucesso

### 4. **Migrations**

1. **`create_mercado_livre_compras_table`**
   - Tabela para armazenar compras
   - Índices para performance (order_id, sku, status+usado)

2. **`create_mercado_livre_planos_table`**
   - Tabela de mapeamento SKU -> Plano
   - Foreign key para planos

3. **`create_mercado_livre_tokens_table`**
   - Tabela para gerenciar tokens
   - Suporte a múltiplos vendedores

4. **`add_usuario_plano_id_to_mercado_livre_compras_table`**
   - Adiciona campo para vincular compra ao plano ativado

### 5. **Views**

#### `ativar-plano/create.blade.php`
- Interface moderna e responsiva
- Validação de formulário
- Mensagens de erro/sucesso
- Design seguindo padrão visual das telas de auth

### 6. **Commands**

#### `InicializarTokensMercadoLivre`
- Comando artisan para inicializar tokens no banco
- Suporta múltiplos vendedores via `--user-id`
- Validação de refresh_token

---

## 🔄 Fluxo Completo da Integração

### **Fluxo 1: Compra no Mercado Livre → Ativação de Plano**

```
1. Cliente compra produto no Mercado Livre
   ↓
2. Mercado Livre envia webhook para /api/webhook/mercadolivre
   ↓
3. PagamentoController recebe notificação
   ↓
4. MercadoLivreService.processarNotificacao()
   - Verifica se já foi processada (evita duplicatas)
   - Identifica tipo de notificação (orders ou payments)
   ↓
5. Se for order:
   - processarOrder()
   - Busca dados completos na API: GET /orders/{order_id}
   - Extrai SKU do pedido
   - Verifica se status é 'paid'
   - Salva compra na tabela mercado_livre_compras
   - Envia mensagem automática para comprador com código
   ↓
6. Se for payment:
   - processarPayment()
   - Busca dados na API: GET /collections/{collection_id}
   - Verifica se status é 'approved'
   - Busca order_id associado
   - Salva compra (se ainda não foi salva)
   ↓
7. Cliente recebe mensagem no Mercado Livre com código
   ↓
8. Cliente acessa /ativar-plano
   ↓
9. Cliente digita código da compra
   ↓
10. AtivarPlanoController.store()
    - Valida código
    - Chama MercadoLivreService.validarCodigoCompra()
    ↓
11. Validação:
    - Verifica se compra existe
    - Verifica se já foi usada
    - Verifica se está paga (status = 'paid')
    - Busca SKU da compra
    - Busca plano associado ao SKU (tabela mercado_livre_planos)
    ↓
12. Ativação:
    - UsuarioPlanoService.ativarPlano()
    - Marca compra como usada
    - Salva usuario_plano_id na compra
    ↓
13. Redireciona para /cards/create
    - Cliente pode criar seus cards digitais
```

### **Fluxo 2: Renovação Automática de Tokens**

```
1. MercadoLivreService é instanciado
   ↓
2. Construtor chama getValidAccessToken()
   ↓
3. Verifica se existe token no banco (mercado_livre_tokens)
   ↓
4. Se existe e é válido (expires_at > agora + 5 minutos):
   - Retorna token do banco
   ↓
5. Se não existe ou está expirado:
   - Busca refresh_token (banco ou .env)
   - Chama renovarToken()
   - Faz POST para /oauth/token com refresh_token
   - Recebe novo access_token e refresh_token
   - Salva no banco
   - Retorna novo access_token
   ↓
6. Se não conseguir renovar:
   - Usa token do .env como fallback (pode estar inválido)
```

---

## 🚧 Dificuldades Encontradas

### **Dificuldades Pré-Sprint (Antes de 02/12/2025)**

#### 1. **Criação de Usuários de Teste via API**
- **Problema**: Múltiplas tentativas de criação de usuários de teste através da API do Mercado Livre
- **Dificuldade**: API não era totalmente clara sobre o processo de criação
- **Solução**: Muitas tentativas até entender o fluxo correto e conseguir criar usuários de teste
- **Tempo**: Várias horas de tentativas

#### 2. **Criação de Produtos de Teste via API**
- **Problema**: Dificuldades significativas na criação de produtos/anúncios via API
- **Dificuldade**: Estrutura de dados complexa e documentação não totalmente clara
- **Solução**: Muitas tentativas até conseguir criar produtos de teste funcionais
- **Tempo**: Várias horas de tentativas

#### 3. **Entendimento dos Tokens da Documentação**
- **Problema**: Documentação do Mercado Livre sobre tokens não era totalmente clara
- **Dificuldade**: 
  - Diferença entre access_token e refresh_token
  - Quando e como renovar tokens
  - Ciclo de vida dos tokens
  - Onde armazenar tokens
- **Solução**: Estudos extensivos da documentação + testes práticos via Postman
- **Tempo**: Várias horas de estudo e testes

#### 4. **Refatoração do Mercado Pago para Mercado Livre**
- **Problema**: Código existente estava integrado com Mercado Pago
- **Dificuldade**: Necessário adaptar toda a lógica para API do Mercado Livre
- **Solução**: Refatoração completa do serviço e endpoints
- **Tempo**: Incluído na sprint

### **Dificuldades Durante a Sprint (02/12 a 04/12/2025)**

#### 1. **Estrutura de Webhooks**
- **Problema**: Mercado Livre envia webhooks em formatos diferentes (orders vs payments)
- **Solução**: Implementação de lógica para identificar tipo e processar adequadamente
- **Tempo**: ~1 hora

#### 2. **Renovação de Tokens**
- **Problema**: Tokens expiram em 6 horas, precisava de renovação automática
- **Solução**: Sistema completo de gerenciamento de tokens com renovação automática
- **Tempo**: ~3-4 horas (incluindo testes)

#### 3. **Extração de SKU**
- **Problema**: SKU pode vir em diferentes lugares dependendo do tipo de notificação
- **Solução**: Lógica robusta para extrair SKU de diferentes estruturas
- **Tempo**: ~1 hora

#### 4. **Prevenção de Duplicatas**
- **Problema**: Mercado Livre pode enviar múltiplas notificações para o mesmo pedido
- **Solução**: Verificação antes de processar + verificação no salvamento
- **Tempo**: ~1 hora

#### 5. **Mapeamento SKU -> Plano**
- **Problema**: Precisava de sistema flexível para mapear SKUs a planos
- **Solução**: Tabela de mapeamento com flag ativo/inativo
- **Tempo**: ~30 minutos

#### 6. **Envio de Mensagens**
- **Problema**: API de mensagens do ML tem estrutura específica
- **Solução**: Implementação seguindo documentação oficial
- **Tempo**: ~1 hora

#### 7. **Timezone e Timestamps**
- **Problema**: Tokens salvos com timezone incorreto
- **Solução**: Ajuste para usar America/Sao_Paulo
- **Tempo**: ~30 minutos

---

## ⏱️ Estimativa de Tempo Gasto

### **Trabalho Pré-Sprint (Antes de 02/12/2025)**
- Estudos das APIs do Mercado Livre: Várias horas
- Criação de usuários de teste (múltiplas tentativas): Várias horas
- Criação de produtos de teste (múltiplas tentativas): Várias horas
- Entendimento dos tokens e documentação: Várias horas
- Testes de API via Postman: Várias horas
- Criação da aplicação no Mercado Livre: ~1 hora

### **Sprint Intensiva (02/12 a 04/12/2025)**

**Período**: 3 dias de trabalho intensivo em casa

| Tarefa | Tempo Estimado |
|--------|---------------|
| Refatoração do código do Mercado Pago para Mercado Livre | 2-3 horas |
| Implementação do webhook básico | 2 horas |
| Processamento de orders | 2 horas |
| Processamento de payments | 1 hora |
| Extração de SKU | 1 hora |
| Sistema de mapeamento SKU->Plano | 1 hora |
| Validação de código de compra | 2 horas |
| Interface de ativação | 1 hora |
| Envio de mensagens automáticas | 1 hora |
| Sistema de renovação de tokens | 3-4 horas |
| Prevenção de duplicatas | 1 hora |
| Testes e ajustes | 3-4 horas |
| Documentação | 1 hora |
| **TOTAL DA SPRINT** | **~20-24 horas** |

*Nota: A sprint foi realizada de forma intensiva nos dias 02/12 a 04/12, com os primeiros commits sendo realizados no dia 03/12 e finalização no dia 04/12. O trabalho prévio de estudos, testes e configuração não está contabilizado neste total.*

---

## 🧪 Testes de API

### **Testes Pré-Sprint (Antes de 02/12/2025)**

Durante o período de estudos e preparação, foram realizados testes extensivos via **Postman**:

1. **Testes de Autenticação**
   - OAuth flow completo
   - Obtenção de access_token e refresh_token
   - Renovação de tokens

2. **Testes de Endpoints**
   - Criação de usuários de teste (múltiplas tentativas)
   - Criação de produtos/anúncios (múltiplas tentativas)
   - Busca de orders
   - Busca de payments/collections
   - Envio de mensagens

3. **Validação de Estruturas de Dados**
   - Análise de respostas da API
   - Identificação de campos obrigatórios
   - Mapeamento de estruturas JSON

### **Desafios nos Testes**

1. **Ambiente de Teste do Mercado Livre**
   - Não há sandbox completo como outros gateways
   - Testes precisam ser feitos com dados reais ou simulados
   - Webhooks precisam ser testados com ferramentas externas (ngrok, etc)

2. **Tokens de Teste**
   - Tokens expiram rapidamente (6 horas)
   - Necessário renovação constante durante testes
   - Refresh tokens precisam ser obtidos via OAuth flow

3. **Webhooks**
   - Dificuldade para testar webhooks localmente
   - Necessário usar ngrok ou similar
   - Mercado Livre precisa de URL pública para enviar notificações

4. **Estrutura de Dados**
   - Respostas da API variam conforme tipo de pedido
   - Alguns campos podem não estar presentes
   - Necessário tratamento robusto de erros

### **Estratégias de Teste Utilizadas na Sprint**

1. **Testes Manuais**
   - Criação de pedidos de teste no Mercado Livre
   - Monitoramento de logs em tempo real
   - Verificação de dados salvos no banco

2. **Testes de Webhook**
   - Uso de Postman/Insomnia para simular webhooks
   - Testes com diferentes tipos de notificações
   - Validação de prevenção de duplicatas

3. **Testes de Token**
   - Comando artisan para inicializar tokens
   - Verificação de renovação automática
   - Testes de expiração

4. **Testes de Validação**
   - Testes com códigos válidos
   - Testes com códigos inválidos
   - Testes com códigos já usados
   - Testes com compras não pagas

---

## 📝 Configuração Necessária

### **Variáveis de Ambiente (.env)**

```env
# Mercado Livre - Credenciais
MERCADOLIVRE_CLIENT_ID=seu_client_id
MERCADOLIVRE_CLIENT_SECRET=seu_client_secret

# Access Token (usado como fallback)
MERCADOLIVRE_ACCESS_TOKEN=seu_access_token

# Refresh Token (OBRIGATÓRIO para renovação automática)
MERCADOLIVRE_REFRESH_TOKEN=seu_refresh_token
```

### **Configuração de Webhook no Mercado Livre**

1. Acessar painel de desenvolvedor
2. Configurar URL de notificação: `https://app.ivcard.com.br/api/webhook/mercadolivre`
3. Selecionar tópicos: `orders`, `orders_v2`, `payments`

### **Mapeamento de SKUs**

Após criar anúncios no Mercado Livre, é necessário mapear SKUs aos planos:

```php
MercadoLivrePlano::create([
    'plano_id' => 1, // ID do plano no sistema
    'sku' => 'SKU_DO_ANUNCIO',
    'descricao' => 'Plano Básico - 1 mês',
    'ativo' => true
]);
```

### **Inicialização de Tokens**

```bash
php artisan mercadolivre:inicializar-tokens
```

---

## 🔍 Pontos de Atenção

### **1. Tokens**
- ⚠️ Tokens expiram em 6 horas
- ✅ Sistema renova automaticamente
- ⚠️ Se refresh_token expirar, precisa reautorizar aplicação

### **2. Webhooks**
- ⚠️ Mercado Livre pode enviar múltiplas notificações
- ✅ Sistema previne duplicatas
- ⚠️ Webhook precisa responder 200 rapidamente

### **3. SKUs**
- ⚠️ SKU deve estar configurado no anúncio do Mercado Livre
- ⚠️ SKU deve estar mapeado na tabela `mercado_livre_planos`
- ✅ Sistema valida antes de ativar plano

### **4. Status de Pedidos**
- ⚠️ Apenas pedidos com status `paid` podem ativar planos
- ✅ Sistema valida status antes de ativar
- ⚠️ Se pedido for cancelado, plano é cancelado automaticamente

### **5. Mensagens Automáticas**
- ⚠️ Requer access_token válido
- ⚠️ Pode falhar se buyer_id ou seller_id não estiverem disponíveis
- ✅ Sistema loga erros sem quebrar o fluxo

---

## 📊 Estatísticas da Sprint (02/12 a 04/12/2025)

- **Arquivos Criados**: 10
- **Arquivos Modificados**: 4
- **Linhas de Código**: ~2.100+
- **Models**: 3
- **Controllers**: 2
- **Services**: 1 (completo - 1.310 linhas)
- **Migrations**: 4
- **Views**: 1
- **Commands**: 1
- **Rotas**: 3 (webhook + ativação)
- **Commits**: 3
- **Duração**: 3 dias de trabalho intensivo

---

## 🎓 Lições Aprendidas

### **Lições do Período Pré-Sprint**

1. **Estudos prévios são essenciais**
   - Investir tempo em entender a API antes de implementar economiza tempo depois
   - Testes via Postman ajudam muito a entender estruturas de dados
   - Documentação pode ser melhorada, mas testes práticos complementam bem

2. **Criação de dados de teste é desafiador**
   - APIs de criação de usuários/produtos podem ser complexas
   - Múltiplas tentativas são normais e fazem parte do aprendizado
   - Persistência é importante quando enfrentando dificuldades

3. **Entendimento de tokens é fundamental**
   - Compreender o ciclo de vida dos tokens evita problemas futuros
   - Documentação sobre tokens pode não ser totalmente clara
   - Testes práticos ajudam a entender melhor que apenas leitura

4. **Refatoração requer planejamento**
   - Mudar de Mercado Pago para Mercado Livre exigiu repensar a arquitetura
   - Código bem estruturado facilita refatorações

### **Lições da Sprint (02/12 a 04/12)**

1. **API do Mercado Livre é complexa**
   - Muitos endpoints diferentes
   - Estrutura de dados varia conforme contexto
   - Documentação pode ser melhorada

2. **Renovação de Tokens é essencial**
   - Tokens expiram rapidamente (6 horas)
   - Renovação automática evita problemas
   - Sistema robusto de gerenciamento é necessário

3. **Webhooks precisam ser idempotentes**
   - Sempre verificar duplicatas
   - Responder rapidamente (200 OK)
   - Processar de forma assíncrona quando possível

4. **Testes são desafiadores**
   - Ambiente de teste limitado
   - Necessário usar ferramentas externas
   - Logs detalhados são essenciais

5. **Mapeamento flexível é importante**
   - SKUs podem mudar
   - Planos podem mudar
   - Sistema deve ser configurável

6. **Sprint intensiva requer organização**
   - Trabalho em casa pode ser produtivo com foco
   - Estudos prévios facilitam implementação rápida
   - Documentação durante o desenvolvimento ajuda muito

---

## 🚀 Próximos Passos Sugeridos

1. **Testes Automatizados**
   - Criar testes unitários para MercadoLivreService
   - Testes de integração para webhooks
   - Testes de renovação de tokens

2. **Monitoramento**
   - Dashboard para monitorar compras
   - Alertas para erros de webhook
   - Métricas de ativação de planos

3. **Melhorias**
   - Fila para processamento assíncrono de webhooks
   - Retry automático em caso de falha
   - Cache de tokens para melhor performance

4. **Documentação**
   - Guia de configuração para novos SKUs
   - Troubleshooting comum
   - Exemplos de uso

---

## 📚 Referências Utilizadas

- [Documentação Oficial do Mercado Livre](https://developers.mercadolivre.com.br/)
- [API de Orders](https://developers.mercadolivre.com.br/pt_br/gerenciamento-de-pedidos)
- [API de Payments](https://developers.mercadolivre.com.br/pt_br/pagamentos)
- [API de Mensagens](https://developers.mercadolivre.com.br/pt_br/mensagens)
- [OAuth e Renovação de Tokens](https://developers.mercadolivre.com.br/pt_br/autenticacao-e-autorizacao)

---

## ✅ Checklist de Entrega

- [x] Webhook recebendo notificações
- [x] Processamento de orders
- [x] Processamento de payments
- [x] Extração de SKU
- [x] Salvamento de compras
- [x] Envio de mensagens automáticas
- [x] Validação de código de compra
- [x] Ativação de planos
- [x] Renovação automática de tokens
- [x] Prevenção de duplicatas
- [x] Interface de ativação
- [x] Mapeamento SKU -> Plano
- [x] Cancelamento de planos
- [x] Logs detalhados
- [x] Documentação

---

**Desenvolvido por**: Equipe iVCard  
**Período**: 02/12 a 04/12/2025  
**Versão**: 1.0

