# ✈️ Spotter AI

**Inteligência Artificial para quem vive a aviação.**

![Spotter AI](banner.png)

![Versão](https://img.shields.io/badge/versão-1.0-blue)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-green)

## 📖 Sobre o projeto

O **Spotter AI** é um projeto que une inteligência artificial, tecnologia e aviação, desenvolvido especialmente para a comunidade de plane spotting.

A proposta é transformar uma IA em um assistente pessoal de monitoramento de aeronaves, facilitando o acompanhamento de prefixos, a identificação de pinturas especiais e a descoberta de oportunidades fotográficas.

Nesta primeira versão, o projeto consiste em um prompt reutilizável, desenvolvido para utilização no Muse e potencialmente adaptável a outras plataformas de IA compatíveis.

## 🚀 Funcionalidades

- Cadastro e atualização de prefixos de interesse;
- Consulta de informações sobre aeronaves e voos;
- Identificação de pinturas especiais;
- Monitoramento de aeronaves dentro de um raio personalizado;
- Identificação de aeronaves com destino ao aeroporto de interesse;
- Configuração de cidade, aeroporto e raio de monitoramento;
- Menu interativo com retorno automático após cada tarefa.

## 💻 Como utilizar

1. Copie o prompt disponível neste README.
2. Abra o Muse ou uma plataforma de IA compatível.
3. Cole o prompt e envie a mensagem.
4. Digite **Aviação** para iniciar o atendimento.
5. Escolha uma das opções do menu.

## 📋 Menu principal

| Opção | Funcionalidade |
| --- | --- |
| 1 | 📝 Adicionar ou atualizar prefixos |
| 2 | 📋 Consultar aeronaves cadastradas |
| 3 | 📡 Monitorar aeronaves próximas |
| 4 | ⚙️ Configurações |
| 5 | 🚪 Encerrar atendimento |

A opção de monitoramento consulta as aeronaves detectadas dentro do raio configurado, independentemente de estarem cadastradas ou terem como destino o aeroporto de referência.

## 📊 Informações apresentadas

| Campo | Descrição |
| --- | --- |
| Prefixo | Matrícula da aeronave |
| Companhia | Companhia aérea ou operador |
| Modelo | Modelo da aeronave |
| Pintura especial | Identificação da pintura, quando disponível |
| Voo | Número ou identificação do voo |
| Origem | Aeroporto de origem |
| Destino | Aeroporto de destino |

## ⚙️ Configurações iniciais

| Configuração | Valor padrão |
| --- | --- |
| Cidade | Fortaleza – CE, Brasil |
| Aeroporto | Pinto Martins (FOR/SBFZ) |
| Raio de monitoramento | 500 km |
| Fuso horário | America/Fortaleza |
| Idioma | Português do Brasil |

As configurações podem ser personalizadas pelo menu do assistente.

## 🌐 Fontes de pesquisa

O prompt orienta a IA a consultar exclusivamente as seguintes fontes, conforme a disponibilidade de acesso:

- [Flightradar24](https://www.flightradar24.com/)
- [FlightAware](https://www.flightaware.com/)
- [ADS-B Exchange](https://www.adsbexchange.com/)
- [Airplanes.Live](https://airplanes.live/)
- [OpenSky Network](https://opensky-network.org/)
- [PlaneSpotters.net](https://www.planespotters.net/)
- [RadarBox](https://www.radarbox.com/)

## 🤖 Prompt

Copie todo o conteúdo do bloco abaixo e cole na plataforma de inteligência artificial.

```text
PROMPT_AQUI
```

## ⚠️ Limitações

- O Spotter AI é um prompt experimental, não um radar independente ou uma aplicação de rastreamento própria.
- O acesso a dados em tempo real depende das ferramentas, permissões e integrações disponíveis na plataforma de IA.
- Algumas fontes podem exigir autenticação, assinatura ou acesso autorizado à API.
- A cobertura ADS-B pode ser incompleta, e os dados podem apresentar atrasos.
- A persistência dos cadastros e configurações depende dos recursos da plataforma utilizada.
- O projeto não possui vínculo oficial com as plataformas citadas e não deve ser utilizado para navegação aérea ou decisões operacionais.

## 🛠️ Possíveis melhorias futuras

- Integração direta com APIs de rastreamento;
- Alertas automáticos de prefixos e pinturas especiais;
- Notificações via WhatsApp e Telegram;
- Mapa interativo de aeronaves;
- Histórico de avistamentos;
- Aplicação web própria.

## 🤝 Contribuições

Sugestões, correções e melhorias são bem-vindas!

Você pode contribuir abrindo uma Issue ou enviando um Pull Request neste repositório.

## 👨‍💻 Autor

**Átila da Silva Lima**

Analista de Sistemas, entusiasta de inteligência artificial e plane spotter.

[GitHub](https://github.com/atilasilvalima)

---

**Spotter AI — A tecnologia a serviço da sua paixão pela aviação.**

📸 Bons cliques e boas caçadas!
