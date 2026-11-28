# 🐾 Pet Care Tracker

Uma carta interativa + um app de cuidados para pets, feito para o celular.
Nasceu como presente para uma veterinária que cuida de 7 bichos em casa e virou uma ferramenta usada todos os dias.

> Esta é a **versão demo**: nomes, textos e imagens são fictícios.
> Senha da tela inicial: **`demo`**

## ✨ Funcionalidades

**💌 Carta**
- Tela de entrada com pergunta secreta (a resposta é comparada por hash SHA-256 e não fica em texto puro)
- Envelope animado que abre ao toque
- Carta em estilo manuscrito, polaroid e recadinhos "escritos" por cada pet, que aparecem conforme a rolagem

**💊 Hoje**
- Remédios diários por pet, com horários: cada dose é um botão que fica verde ao ser marcada e vermelho se passou da hora
- Barra de progresso do dia ("3 de 5 doses dadas"), que zera à meia-noite
- Lembretes com data opcional (amarelo = hoje, vermelho = atrasado)
- Alertas automáticos de vacina, vermífugo e antipulgas vencendo
- Anotações por pet (alergias, comportamento, medicação contínua)

**🩺 Carteirinha**
- Status por pet: 🟢 em dia · 🟡 vence em até 15 dias · 🔴 atrasado
- "Feito hoje" calcula a próxima data sozinho, e o intervalo de cada cuidado é editável
- Histórico de peso com gráfico
- Backup e restauração dos dados em JSON

## 🛠️ Tecnologias
- **HTML + CSS + JavaScript puro**: um único arquivo, sem framework e sem build
- **localStorage** para guardar os dados no aparelho (funciona offline)
- **Web App Manifest**: pode ser instalado na tela inicial do celular como app
- CSS com variáveis, `env(safe-area-inset-*)` para iPhone, animações e `IntersectionObserver`
- `crypto.subtle` (SHA-256) para a pergunta secreta

## 🚀 Como rodar
Não precisa instalar nada. Qualquer servidor estático serve:

```bash
npx serve .
# ou
python -m http.server 8000
```

Para publicar, basta arrastar a pasta no [Netlify Drop](https://app.netlify.com/drop) ou usar GitHub Pages.

## 🎨 Personalizar
Tudo fica no `index.html`:
- **Pets:** array `PETS` (nome, tipo, descrição, foto, recadinho)
- **Cuidados e intervalos:** objeto `CUIDADOS`
- **Carta:** procure por `Carta de exemplo`
- **Pergunta secreta:** troque o texto da pergunta e o array `RESPOSTAS_HASH` (instruções no código)
- **Imagens:** pasta `img/`

## 📱 Instalar no iPhone
Abra no **Safari**, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.
