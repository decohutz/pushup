# MVP — App iPhone para desbloquear redes sociais com exercício

## 1. Visão geral

### Nome provisório
**UnlockFit**

### Proposta
Criar um aplicativo para iPhone que restringe o acesso a apps de redes sociais selecionados pelo usuário e só libera o uso por um período curto após a execução correta de um exercício validado por câmera.

### Exercícios do MVP
- Agachamento
- Flexão

### Princípio técnico
O app será construído em cima das APIs nativas da Apple para controle de apps e monitoramento de uso:
- **FamilyControls**
- **ManagedSettings**
- **DeviceActivity**

Para validação corporal e detecção do movimento, o app usará:
- **AVFoundation** para câmera
- **Vision** para detecção de pose corporal humana

A documentação oficial da Apple confirma que o ecossistema de Screen Time oferece frameworks para seleção e restrição de apps, e que o Vision detecta pontos corporais como ombros, cotovelos, punhos, quadris, joelhos e tornozelos. :contentReference[oaicite:0]{index=0}

---

## 2. Objetivo do MVP

### Objetivo principal
Permitir que o usuário:
1. escolha os apps que quer restringir;
2. configure um exercício e uma meta;
3. abra o app;
4. realize o exercício diante da câmera;
5. tenha o desbloqueio temporário concedido apenas se a execução for válida;
6. volte a ter os apps restringidos automaticamente ao final da janela de uso.

### Resultado esperado
O MVP precisa funcionar no aparelho real e provar 4 coisas:
- o bloqueio dos apps funciona;
- o desbloqueio temporário funciona;
- a câmera detecta o corpo com rigidez mínima aceitável;
- a repetição só conta quando o movimento for realmente completo.

---

## 3. Escopo do MVP

### Incluído
- iPhone
- iOS com suporte às APIs de Screen Time e Vision
- seleção de apps a restringir
- bloqueio e desbloqueio temporário
- câmera em tempo real
- detecção de pose corporal
- sobreposição visual do esqueleto corporal
- validação de agachamento
- validação de flexão
- contagem rígida de repetições
- histórico simples do dia
- persistência local de configurações

### Fora do MVP
- reconhecimento de identidade da pessoa
- múltiplas pessoas simultâneas
- integração com Apple Watch
- ranking
- multiplayer
- gamificação avançada
- integração com HealthKit
- analytics avançado
- painel web
- monetização
- App Store como primeira meta

---

## 4. Restrições reais da plataforma

### 4.1 Controle de apps no iPhone
No iPhone, o app não terá liberdade irrestrita sobre outros apps como em Android. O bloqueio deve seguir o modelo nativo de Screen Time da Apple por meio de FamilyControls, ManagedSettings e DeviceActivity. :contentReference[oaicite:1]{index=1}

### 4.2 Detecção corporal
O Vision fornece detecção de pose corporal por pontos articulares, o que é adequado para este projeto. A Apple também mantém documentação e exemplos para detecção de pose e ações em vídeo ao vivo. :contentReference[oaicite:2]{index=2}

### 4.3 Rigidez viável
O MVP será rígido em validação de pose e movimento, mas não tentará fazer avaliação biomecânica profissional. A meta é impedir contagem frouxa e reduzir fraudes simples.

---

## 5. Requisitos do produto

## 5.1 Requisitos funcionais

### RF01 — Onboarding
O app deve apresentar uma introdução breve explicando:
- que ele restringe apps escolhidos pelo usuário;
- que a liberação depende de exercício;
- que o desbloqueio é temporário;
- que serão necessárias permissões de câmera e Screen Time.

### RF02 — Permissões
O app deve solicitar:
- permissão de câmera;
- autorização para uso do fluxo de Screen Time / Family Controls.

### RF03 — Seleção de apps
O usuário deve conseguir selecionar os apps que serão restringidos por meio do seletor compatível com FamilyControls.

### RF04 — Configuração do desafio
O usuário deve configurar:
- exercício: agachamento ou flexão;
- meta de repetições;
- tempo de liberação temporária.

### RF05 — Restrição dos apps
O app deve aplicar restrição aos apps escolhidos.

### RF06 — Sessão de desbloqueio
O usuário deve poder iniciar uma sessão de desbloqueio pelo app.

### RF07 — Validação corporal inicial
Antes de contar qualquer repetição, o app deve detectar:
- uma pessoa válida no enquadramento;
- pontos corporais mínimos;
- postura inicial aceitável para o exercício.

### RF08 — Sobreposição corporal
Durante a sessão, o app deve mostrar visualmente os pontos ou o esqueleto do corpo detectado.

### RF09 — Contagem rígida
O app só deve contar uma repetição quando houver:
- pose válida;
- amplitude mínima;
- ciclo completo;
- retorno à posição inicial;
- estabilidade suficiente.

### RF10 — Desbloqueio temporário
Ao concluir a meta, o app deve remover a restrição por um tempo limitado.

### RF11 — Rebloqueio automático
Ao fim do tempo de liberação, o app deve restaurar a restrição.

### RF12 — Histórico simples
O app deve registrar localmente:
- número de desbloqueios do dia;
- total de repetições feitas;
- horário do último desbloqueio.

---

## 5.2 Requisitos não funcionais

### RNF01 — Interface
A interface deve ser simples, direta e clara.

### RNF02 — Feedback visual
O usuário deve receber feedback em tempo real:
- corpo detectado;
- corpo mal enquadrado;
- exercício válido;
- repetição contada;
- erro de execução.

### RNF03 — Persistência local
As configurações e histórico básico devem ser armazenados localmente.

### RNF04 — Desempenho
A detecção de pose deve funcionar com latência baixa o suficiente para o usuário perceber resposta quase imediata.

### RNF05 — Robustez mínima
O app deve pausar a contagem quando perder rastreamento corporal.

### RNF06 — Privacidade
As imagens da câmera não devem precisar ser enviadas para servidor no MVP. Todo o processamento deve ocorrer localmente no aparelho.

---

## 6. Fluxo do usuário

## 6.1 Primeiro uso
1. usuário abre o app;
2. lê a proposta;
3. concede permissões;
4. seleciona Instagram, TikTok ou outros apps compatíveis;
5. escolhe exercício;
6. escolhe meta;
7. escolhe tempo de liberação;
8. ativa a rotina.

## 6.2 Uso diário
1. usuário quer acessar um app restrito;
2. percebe que o app está bloqueado;
3. abre o UnlockFit;
4. toca em **Desbloquear com exercício**;
5. escolhe ou confirma o exercício configurado;
6. posiciona o corpo diante da câmera;
7. o app valida presença corporal;
8. o app valida postura inicial;
9. o app acompanha o movimento;
10. ao atingir a meta, concede a liberação temporária;
11. ao final do tempo, reaplica a restrição.

---

## 7. Regras de negócio

### RB01 — Só inicia com corpo válido
O exercício só pode começar quando existir exatamente uma pessoa válida no enquadramento.

### RB02 — Pontos mínimos obrigatórios
Para iniciar a validação, o app deve detectar os pontos corporais essenciais com confiança mínima:
- cabeça ou referência superior;
- ombros;
- cotovelos;
- punhos;
- quadril;
- joelhos;
- tornozelos.

A Apple documenta body landmarks detectáveis pelo Vision, incluindo punhos, cotovelos, ombros, quadris, joelhos e tornozelos. :contentReference[oaicite:3]{index=3}

### RB03 — Sem pose inicial válida, não conta
O contador só é habilitado quando a postura inicial do exercício estiver correta.

### RB04 — Repetição incompleta não conta
Movimento parcial não gera contagem.

### RB05 — Perda de rastreamento pausa a sessão
Se os pontos corporais desaparecerem ou ficarem instáveis, a sessão deve pausar.

### RB06 — Sem spam de movimento
Movimentos rápidos demais ou sem amplitude mínima devem ser rejeitados.

### RB07 — Uma repetição por ciclo completo
O contador deve exigir retorno completo à posição inicial para contar a próxima repetição.

### RB08 — Liberação temporária obrigatória
O desbloqueio nunca é permanente no MVP.

---

## 8. Estratégia de validação corporal

## 8.1 Abordagem escolhida
O app usará **esqueleto corporal por landmarks**, e não reconhecimento facial nem identificação pessoal.

### Justificativa
Isso é melhor porque:
- é compatível com o Vision;
- é mais leve;
- é mais confiável para exercício;
- atende exatamente ao objetivo de validar braços, pernas, tronco e cabeça.

## 8.2 O que será desenhado na tela
A câmera exibirá:
- pontos nas articulações;
- linhas conectando os pontos;
- destaque em verde quando o rastreamento estiver bom;
- aviso em amarelo ou vermelho quando faltar enquadramento ou estabilidade.

## 8.3 Critérios de entrada da sessão
Para iniciar a contagem, o app exige:
- 1 pessoa detectada;
- enquadramento suficiente;
- confiança mínima nos pontos;
- postura inicial compatível com o exercício.

---

## 9. Validação do agachamento

## 9.1 Objetivo
Contar apenas agachamentos completos.

## 9.2 Pose inicial esperada
- usuário em pé;
- tronco visível;
- quadris, joelhos e tornozelos visíveis;
- braços não precisam estar em posição específica;
- corpo razoavelmente alinhado ao enquadramento.

## 9.3 Estados do movimento
O validador de agachamento trabalhará com estados:

- `idle`
- `ready`
- `descending`
- `bottom`
- `ascending`
- `completed`

## 9.4 Regra de contagem
Uma repetição só conta quando ocorrer:
1. posição alta válida;
2. descida suficiente;
3. posição baixa válida;
4. subida completa;
5. retorno à posição alta válida.

## 9.5 Regras de rigidez
- joelhos e quadris devem permanecer detectáveis;
- a descida precisa ultrapassar um limiar mínimo;
- não contar “semi agachamento”;
- não contar movimentos com perda grave de pose;
- não contar se a pessoa sair parcialmente do enquadramento.

## 9.6 Sinal técnico possível
A lógica pode usar relações entre:
- altura relativa do quadril;
- ângulo do joelho;
- deslocamento vertical do tronco.

---

## 10. Validação da flexão

## 10.1 Objetivo
Contar apenas flexões completas.

## 10.2 Pose inicial esperada
- corpo em posição alta;
- braços suficientemente estendidos;
- tronco alinhado;
- quadril e pernas detectáveis.

## 10.3 Estados do movimento
- `idle`
- `ready`
- `descending`
- `bottom`
- `ascending`
- `completed`

## 10.4 Regra de contagem
Uma repetição só conta quando ocorrer:
1. posição alta válida;
2. descida suficiente;
3. posição baixa válida;
4. subida completa;
5. retorno integral à posição alta.

## 10.5 Regras de rigidez
- ombros, cotovelos, punhos e quadril precisam permanecer válidos;
- amplitude mínima obrigatória;
- não contar “meia flexão”;
- não contar se o corpo perder alinhamento grosseiro;
- não contar se houver oscilação insuficiente para caracterizar repetição real.

## 10.6 Observação honesta
A flexão é mais difícil que o agachamento em câmera comum, porque há mais oclusão e dependência do ângulo de captura. Ainda assim, o Vision permite detecção de pose suficiente para um MVP sério, desde que a UX force um enquadramento bom. :contentReference[oaicite:4]{index=4}

---

## 11. Telas do aplicativo

## 11.1 Tela 1 — Splash
### Objetivo
Exibir marca e carregar configurações iniciais.

### Elementos
- logo
- nome do app
- loading curto

---

## 11.2 Tela 2 — Boas-vindas
### Objetivo
Explicar a proposta em linguagem simples.

### Elementos
- título
- texto explicativo
- botão **Começar**

---

## 11.3 Tela 3 — Permissões
### Objetivo
Solicitar permissões necessárias.

### Elementos
- card da câmera
- card de Screen Time
- status de cada uma
- botão para autorizar

---

## 11.4 Tela 4 — Seleção de apps
### Objetivo
Permitir escolher os apps a restringir.

### Elementos
- Family Activity Picker
- resumo dos apps escolhidos
- botão **Salvar seleção**

---

## 11.5 Tela 5 — Configuração do desafio
### Objetivo
Configurar exercício e regra.

### Elementos
- seletor de exercício
- seletor de repetições
- seletor de duração do desbloqueio
- botão **Ativar rotina**

### Valores padrão sugeridos
- exercício: agachamento
- meta: 10
- tempo de liberação: 15 minutos

---

## 11.6 Tela 6 — Home
### Objetivo
Ser o centro do produto.

### Elementos
- status atual: bloqueado ou liberado
- apps controlados
- exercício atual
- meta atual
- tempo restante, se houver
- botão **Desbloquear com exercício**
- botão **Editar configuração**
- botão **Ver histórico**

---

## 11.7 Tela 7 — Câmera / exercício
### Objetivo
Executar a sessão de validação.

### Elementos
- preview de câmera
- esqueleto corporal sobreposto
- contador grande
- status de rastreamento
- instrução breve
- barra de progresso
- botão cancelar

### Mensagens possíveis
- “Posicione seu corpo inteiro”
- “Aproxime-se um pouco”
- “Afaste-se um pouco”
- “Braço não detectado”
- “Pronto para começar”
- “Desça mais”
- “Suba completamente”
- “Repetição válida”

---

## 11.8 Tela 8 — Sucesso
### Objetivo
Informar a liberação temporária.

### Elementos
- mensagem de sucesso
- tempo liberado
- contador regressivo opcional
- botão **Voltar para a home**

---

## 11.9 Tela 9 — Histórico
### Objetivo
Mostrar acompanhamento básico.

### Elementos
- desbloqueios hoje
- total de repetições hoje
- último desbloqueio
- exercício mais usado no dia

---

## 12. Arquitetura técnica

## 12.1 Stack
- **Swift**
- **SwiftUI**
- **AVFoundation**
- **Vision**
- **FamilyControls**
- **ManagedSettings**
- **DeviceActivity**
- **UserDefaults** ou armazenamento local simples

A Apple documenta explicitamente o fluxo de Screen Time API com Family Controls e Managed Settings, além da detecção de pose corporal com Vision. :contentReference[oaicite:5]{index=5}

---

## 12.2 Estrutura de módulos

### 1. `PermissionManager`
Responsável por:
- pedir permissão de câmera;
- solicitar autorização de Screen Time;
- expor status das permissões.

### 2. `AppSelectionManager`
Responsável por:
- armazenar a seleção de apps;
- serializar tokens de apps escolhidos;
- recuperar a seleção salva.

### 3. `AppRestrictionManager`
Responsável por:
- aplicar restrição;
- remover restrição;
- reaplicar restrição;
- sincronizar estado com a sessão atual.

### 4. `UnlockSessionManager`
Responsável por:
- iniciar a janela temporária;
- calcular horário de término;
- verificar se a sessão ainda está ativa;
- encerrar sessão automaticamente.

### 5. `CameraSessionManager`
Responsável por:
- abrir a câmera;
- configurar a captura de frames;
- entregar frames para análise.

### 6. `PoseDetectionService`
Responsável por:
- rodar o request de pose corporal;
- extrair landmarks;
- fornecer pontos com confiança.

### 7. `SkeletonOverlayRenderer`
Responsável por:
- desenhar pontos;
- desenhar conexões;
- destacar ausência de rastreamento.

### 8. `PoseValidationService`
Responsável por:
- verificar se existe uma pessoa válida;
- checar enquadramento;
- validar pontos mínimos;
- aprovar ou reprovar início da sessão.

### 9. `ExerciseFormValidator`
Responsável por:
- validar pose inicial;
- validar amplitude;
- validar retorno;
- impedir contagem incorreta.

### 10. `RepCounter`
Responsável por:
- gerenciar máquina de estados;
- contar repetições válidas;
- evitar duplicação;
- aplicar debounce temporal.

### 11. `HistoryManager`
Responsável por:
- salvar histórico diário;
- atualizar estatísticas;
- fornecer dados para a tela de histórico.

---

## 13. Estrutura de pastas sugerida

```text
QuickFit/
├── App/
│   ├── UnlockFitApp.swift
│   ├── AppCoordinator.swift
│   └── AppState.swift
│
├── Models/
│   ├── ExerciseType.swift
│   ├── UserSettings.swift
│   ├── UnlockSession.swift
│   ├── DailyStats.swift
│   ├── PosePoint.swift
│   ├── PoseValidationResult.swift
│   └── RepState.swift
│
├── Managers/
│   ├── PermissionManager.swift
│   ├── AppSelectionManager.swift
│   ├── AppRestrictionManager.swift
│   ├── UnlockSessionManager.swift
│   ├── CameraSessionManager.swift
│   ├── HistoryManager.swift
│   └── TimerManager.swift
│
├── Services/
│   ├── PoseDetectionService.swift
│   ├── PoseValidationService.swift
│   ├── ExerciseFormValidator.swift
│   ├── SquatValidator.swift
│   ├── PushupValidator.swift
│   ├── RepCounter.swift
│   └── SkeletonOverlayRenderer.swift
│
├── Screens/
│   ├── SplashView.swift
│   ├── WelcomeView.swift
│   ├── PermissionsView.swift
│   ├── AppPickerView.swift
│   ├── WorkoutSetupView.swift
│   ├── HomeView.swift
│   ├── WorkoutCameraView.swift
│   ├── SuccessView.swift
│   └── HistoryView.swift
│
├── Components/
│   ├── PrimaryButton.swift
│   ├── StatusCard.swift
│   ├── PermissionCard.swift
│   ├── CountdownBadge.swift
│   ├── RepCounterView.swift
│   └── CameraOverlayView.swift
│
├── Extensions/
│   ├── Date+Extensions.swift
│   ├── Color+Extensions.swift
│   └── CGPoint+Extensions.swift
│
└── Resources/
    └── Assets.xcassets
```

## 15. Máquina de estados da repetição

## 15.1 Estados gerais
- `idle`
- `ready`
- `descending`
- `bottom`
- `ascending`
- `completed`

## 15.2 Regra geral
A repetição só conta ao atravessar os estados corretos em ordem.

### Fluxo esperado
`idle -> ready -> descending -> bottom -> ascending -> completed -> ready`

### Regras extras
- se a pose sumir: voltar para `idle`;
- se houver movimento parcial sem amplitude: não avançar para `completed`;
- se o usuário fizer um gesto muito rápido: invalidar;
- se não houver retorno ao topo: não contar.

---

## 16. Lógica do desbloqueio

## 16.1 Estados de bloqueio
- `restricted`
- `unlocking`
- `unlocked_temporarily`
- `expired`

## 16.2 Fluxo
1. estado inicial `restricted`;
2. usuário inicia exercício;
3. ao atingir meta: `unlocking`;
4. restrição é removida;
5. estado vira `unlocked_temporarily`;
6. timer chega ao fim;
7. restrição volta;
8. estado vira `expired` e depois `restricted`.

---

## 17. Critérios rígidos de validação

## 17.1 Pessoa válida
Para o app considerar a pessoa válida:
- deve haver apenas 1 pessoa principal;
- landmarks essenciais devem existir;
- confiança mínima por ponto deve ultrapassar um limiar;
- o corpo deve caber minimamente no enquadramento.

## 17.2 Enquadramento
### Agachamento
- preferir corpo inteiro;
- cabeça, quadril, joelhos e tornozelos precisam aparecer.

### Flexão
- corpo inteiro preferencialmente;
- ao menos cabeça/tronco, braços, quadril e pernas devem estar bem detectáveis.

## 17.3 Antifraude simples
O app não contará:
- movimentos curtos demais;
- movimentos rápidos demais;
- corpo parcialmente fora do quadro;
- perda recorrente de articulações;
- tremidas insuficientes para caracterizar repetição.

---

## 18. Persistência local

## 18.1 Dados persistidos
- exercício selecionado;
- meta selecionada;
- duração do desbloqueio;
- apps selecionados;
- sessão de desbloqueio ativa;
- histórico do dia.

## 18.2 Solução do MVP
- `UserDefaults` para configurações;
- persistência simples local para histórico do dia;
- sem backend no MVP.

---

## 19. Tratamento de erros

### Caso 1 — câmera negada
Mensagem:
**“A câmera precisa estar habilitada para validar o exercício.”**

### Caso 2 — autorização de controle não concedida
Mensagem:
**“É necessário permitir o controle dos apps para ativar o bloqueio.”**

### Caso 3 — corpo não detectado
Mensagem:
**“Posicione seu corpo melhor na câmera.”**

### Caso 4 — articulações insuficientes
Mensagem:
**“Não foi possível validar seus movimentos. Ajuste seu enquadramento.”**

### Caso 5 — sessão expirou
Mensagem:
**“Seu tempo terminou. Para liberar novamente, conclua um novo exercício.”**

### Caso 6 — falha ao reaplicar restrição
Mensagem:
**“O app não conseguiu restaurar a restrição. Tente reativar a rotina.”**

---

## 20. Critérios de aceite do MVP

## 20.1 Critérios funcionais
- usuário consegue configurar o app no primeiro uso;
- usuário consegue selecionar apps para restringir;
- o app restringe os apps escolhidos;
- a câmera detecta uma pessoa válida;
- o app desenha o esqueleto corporal;
- o app valida agachamento;
- o app valida flexão;
- o contador não aceita repetição claramente incompleta;
- ao atingir a meta, o desbloqueio temporário é concedido;
- o bloqueio volta automaticamente no fim do tempo;
- o histórico do dia é salvo localmente.

## 20.2 Critérios de qualidade
- feedback visual compreensível;
- fluxo não confuso;
- latência aceitável;
- sem travamentos no fluxo principal;
- contagem minimamente consistente em uso real.

---

## 21. Riscos reais do projeto

### Risco 1 — limitações do ecossistema Screen Time
As APIs de Screen Time permitem o fluxo principal, mas o comportamento no mundo real pode exigir testes cuidadosos no aparelho, especialmente em relação a autorização, sincronização e rebloqueio.

### Risco 2 — flexão mais instável que agachamento
Flexão depende mais do ângulo de câmera e do enquadramento.

### Risco 3 — UX ruim se a validação for rígida demais
Se o app exigir perfeição excessiva, ele pode frustrar o usuário.

### Risco 4 — UX ruim se a validação for frouxa demais
Se ele contar qualquer movimento, perde totalmente o valor.

### Conclusão
O equilíbrio correto é:
- rigidez suficiente para evitar fraude simples;
- tolerância suficiente para uso real.

---

## 22. Ordem ideal de desenvolvimento

### Fase 1 — Base
1. criar projeto SwiftUI;
2. estruturar modelos e managers;
3. montar fluxo de onboarding;
4. solicitar permissões.

### Fase 2 — Controle de apps
5. integrar FamilyControls;
6. selecionar apps;
7. aplicar restrição;
8. testar desbloqueio manual temporário;
9. testar rebloqueio automático.

### Fase 3 — Câmera e pose
10. integrar câmera;
11. integrar Vision para body pose;
12. desenhar skeleton overlay;
13. validar presença corporal.

### Fase 4 — Exercícios
14. implementar validador de agachamento;
15. implementar contagem;
16. implementar validador de flexão;
17. implementar mensagens de feedback.

### Fase 5 — Fechamento do MVP
18. histórico local;
19. testes em aparelho;
20. refinamento de UX;
21. correção de bugs críticos.

---

## 23. Definição final do MVP

### O MVP será considerado pronto quando entregar:
- iPhone
- app funcional em SwiftUI
- autorização de câmera e Screen Time
- seleção de apps a restringir
- bloqueio dos apps escolhidos
- câmera com detecção corporal
- skeleton overlay
- validação rígida de agachamento
- validação rígida de flexão
- meta configurável
- liberação temporária
- rebloqueio automático
- histórico diário simples

---

## 24. Decisões de produto já fechadas

### Decisão 1
Não haverá reconhecimento de identidade da pessoa no MVP.

### Decisão 2
A validação será por pose corporal e landmarks.

### Decisão 3
A contagem será rígida e baseada em máquina de estados.

### Decisão 4
O desbloqueio será sempre temporário.

### Decisão 5
O processamento de câmera será local no aparelho.

### Decisão 6
O projeto começará sem backend.

---

## 25. Resumo executivo

Este MVP é tecnicamente viável no iPhone, desde que o projeto respeite o modelo nativo de Screen Time da Apple para restringir apps e use Vision para detectar e validar a execução do exercício.

O produto ideal para a primeira entrega é:
- restrição de redes sociais escolhidas pelo usuário;
- liberação apenas após agachamentos ou flexões válidos;
- validação corporal visual com esqueleto;
- contagem rígida;
- desbloqueio por poucos minutos;
- rebloqueio automático;
- tudo processado localmente no iPhone.

Esse escopo já é suficiente para virar um MVP real, testável e coerente com as limitações da plataforma.