# Ripple — Aplicativo (Protótipo Visual)

<p align="center">
  <img src="asset/ripple-banner.png" alt="Ripple — Conceito da Boia Inteligente" width="100%">
</p>

> **Interface conceitual em Progressive Web App (PWA) para o sistema de segurança de piscinas Ripple.**

> [!WARNING]
> **Status do Projeto: Protótipo / Mock Visual (PoC)**  
> Este repositório contém exclusivamente a **prova de conceito visual de interface (UX/UI)** com dados e comportamentos simulados. **Ele não possui conexão real (Bluetooth/Wi-Fi/Nuvem) com a boia física ou com o firmware.**
>
> - **Aplicativo Funcional (Android + API):** [`manoelnobrega/Ripple`](https://github.com/manoelnobrega/Ripple) — implementação funcional em .NET MAUI + ASP.NET Core que embarca esta interface (`HybridWebView`) com conexão BLE real, histórico em banco de dados e notificações push.
> - **Firmware da Boia (ESP32-S3):** [`samuelocosta/ripple-firmware`](https://github.com/samuelocosta/ripple-firmware) — firmware embarcado na boia física com detecção inercial de quedas, BLE (NUS) e BLE OTA.

---

## Sobre o Protótipo

O **Ripple App** foi concebido para validar a experiência de uso (UX/UI) no monitoramento de piscinas contra quedas acidentais. Ele foi construído em tecnologia web pura (*vanilla*), sem necessidade de instalação de pacotes pesados ou etapas de compilação, e funciona como PWA instalável no celular.

### Telas e Funcionalidades Simuladas:
- **Início (`#inicio`):**
  - Indicador visual de estado (*Piscina segura* vs. *Queda detectada!*).
  - Nível de bateria e status da boia fictícios.
  - **Botão de simulação de alerta:** demonstra o fluxo de disparo de emergência com vibração tátil no celular (`navigator.vibrate`) e botões de resposta rápida (*"Estou indo"* / *"Alarme falso"*).
- **Visão Geral (`#visao-geral`):**
  - Painel de métricas de diagnóstico (qualidade do sinal, sensibilidade, contadores mensais de eventos e lista de responsáveis).
- **Histórico (`#historico`):**
  - Gráfico dinâmico de barras simulando frequência de eventos semanais e mensais com lista cronológica.

---

## Estrutura do Repositório

```text
ripple-app/
├── asset/                  # Imagens e ícones da aplicação (PWA / Touch Icons / Banner)
│   ├── apple-touch-icon.png
│   ├── icon-192.png
│   ├── icon-512.png
│   └── ripple-banner.png
├── index.html              # Interface, layout e regras do protótipo (SPA Vanilla)
├── manifest.webmanifest    # Manifesto PWA configurado com os caminhos da pasta asset/
└── README.md               # Documentação técnica do projeto
```

---

## Tecnologias

- **HTML5 + CSS3:** Layout responsivo simulando formato de smartphone em telas grandes e adaptável a telas móveis (com suporte a *safe area* de entalhes/notch).
- **JavaScript Vanilla:** Navegação SPA por *hash* e renderização dos dados simulados.
- **PWA (Progressive Web App):** Manifesto e ícones prontos para instalação na tela inicial (*Add to Home Screen*).

---

## Como Executar

Basta abrir o `index.html` no navegador ou usar um servidor estático simples:

```bash
# Com Python:
python -m http.server 8000

# Ou com Node.js:
npx serve .
```

Acesse: `http://localhost:8000` (ou `http://IP_DA_SUA_MAQUINA:8000` pelo celular na mesma rede Wi-Fi).

---

## Ecossistema Ripple (Implementação Funcional)

A evolução funcional deste protótipo já foi implementada no ecossistema oficial do projeto:

- **[`manoelnobrega/Ripple`](https://github.com/manoelnobrega/Ripple) (Aplicativo Funcional + Backend):** utiliza esta interface web dentro de um `HybridWebView` em **.NET MAUI (Android)**, conectando-se diretamente à boia via **BLE (Nordic UART Service)**, persistindo eventos e responsáveis em uma API **ASP.NET Core + SQLite** e enviando alertas push via **Firebase Cloud Messaging (FCM)**.
- **[`samuelocosta/ripple-firmware`](https://github.com/samuelocosta/ripple-firmware) (Firmware da Boia):** firmware para **ESP32-S3** (ESP-IDF + NimBLE) responsável pela detecção inercial de quedas, telemetria de bateria, alertas BLE em tempo real e atualizações BLE OTA.

Este repositório ([`victor-torres05/ripple-app`](https://github.com/victor-torres05/ripple-app)) permanece como referência isolada do **mock visual / protótipo PWA** para demonstração rápida em navegador.
