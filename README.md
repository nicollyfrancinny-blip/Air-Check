# Air-Check
Aplicativo iOS focado em monitoramento da qualidade do ar, arquitetura MVVM e Design Inclusivo (VoiceOver).
# 🍃 AirCheck — Qualidade do Ar & Acessibilidade

O **AirCheck** é um conceito de aplicativo em Swift projetado para fornecer dados de qualidade do ar de forma inclusiva e acessível para todos os perfis de usuários, incluindo pessoas com deficiência visual ou sensibilidade respiratória.

## 📱 Recursos e Pilar de Design Inclusivo
* **Integração com VoiceOver:** Leitura textual otimizada e agrupada (`accessibilityLabel`) para que leitores de tela transmitam o status do ar com clareza.
* **Alertas Contextuais:** Recomendações de saúde adaptadas para o nível de AQI (Air Quality Index).
* **Tipografia Dinâmica:** Suporte a contraste elevado e textos escaláveis.

## 🏗️ Arquitetura (MVVM)
O projeto foi estruturado no padrão **Model-View-ViewModel** para garantir separação de responsabilidades e código testável:
* `AirQualityModel.swift`: Definição de dados e lógica de texto legível por acessibilidade.
* `AirQualityViewModel.swift`: Processamento de regras de negócio e estado da aplicação.
* `AirCheckView.swift`: Interface reativa em SwiftUI.

## 🛠️ Como Testar
O código pode ser executado diretamente em editores online como o [SwiftFiddle](https://swiftfiddle.com) ou no Xcode.
