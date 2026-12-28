# 🏍️ Rota de Entregas

**Aplicação web que monta a rota do motoboy, da comanda até a última entrega.**

O Rota de Entregas é um aplicativo feito para o motoboy que trabalha no fixo, direto para pizzarias, hamburguerias e lanchonetes.

Quem entrega por aplicativo de delivery já recebe o endereço e a rota prontos. Quem trabalha no fixo pega a comanda no papel, procura cada endereço e decide a ordem sozinho antes de sair. O projeto resolve essa parte: o motoboy escaneia ou digita os endereços, o app coloca as paradas em ordem e abre tudo no Google Maps.

🔗 **Acesse:** https://r4phaelfiore.github.io/entregas/

> O nome é provisório e o projeto está em fase de testes.

## 🚀 Funcionalidades

- **Leitura da comanda:** lê o endereço pela câmera, por uma foto ou por um print, e deixa corrigir antes de adicionar.
- **Várias paradas:** junta as entregas em uma única rota.
- **Ordem automática:** organiza da parada mais perto para a mais longe, com opção de mudar na mão.
- **Google Maps:** abre a rota com até 10 paradas por vez, já na ordem.
- **Onde já fui:** guarda as entregas feitas e avisa quando o endereço, a rua ou a região já foi visitada.
- **Custo da rota:** calcula a distância, a gasolina, a manutenção e quanto sobra do valor recebido.
- **Ponto de partida:** sai de um endereço fixo, como a loja, ou da localização do GPS.
- **Modo claro e escuro:** para usar de dia ou à noite.

## 📖 Como usar

1. Abra o link no navegador do celular e adicione à tela inicial.
2. Em **Ajustes**, informe a cidade com o estado, por exemplo `São Lourenço, MG`.
3. Preencha o ponto de partida ou permita o uso da localização.
4. Na aba **Rota**, escaneie a comanda ou digite rua e número.
5. Confira a ordem das paradas e toque em **Abrir no Google Maps**.
6. Ao concluir cada entrega, toque em **Entreguei** para salvar no histórico.

💡 Para ver o custo, preencha na aba **Custo** os km por litro da moto e o preço da gasolina.

## 🛠️ Tecnologias

O app inteiro fica em um único arquivo, sem instalação e sem servidor próprio.

| Tecnologia | Uso |
| --- | --- |
| HTML, CSS e JavaScript | Interface e lógica do app |
| [Tesseract.js](https://github.com/naptha/tesseract.js) | Leitura do texto da comanda |
| [Nominatim](https://nominatim.org/) e [Photon](https://photon.komoot.io/) | Busca dos endereços no mapa |
| [ViaCEP](https://viacep.com.br/) | Consulta do endereço pelo CEP |
| [OSRM](https://project-osrm.org/) | Distância pelas ruas |
| Google Maps | Navegação |
| GitHub Pages | Hospedagem |

Os dados de mapa são de © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright).

## 💻 Rodando no computador

```bash
git clone https://github.com/R4phaelFiore/entregas.git
cd entregas
python -m http.server 8000
```

Depois, abra `http://localhost:8000` no navegador.

## 🔒 Privacidade

- A rota, o histórico e os ajustes ficam salvos somente no navegador de quem usa.
- A foto da comanda é lida no próprio aparelho e não é enviada para nenhum servidor.
- Os endereços e as coordenadas são consultados nos serviços de mapa listados acima, para localizar as paradas e calcular a distância.
- Limpar os dados do navegador apaga o histórico.

## ⚠️ Limitações conhecidas

- O app precisa de internet.
- Comanda escrita à mão pode ser lida errado, por isso vale conferir o endereço.
- Em algumas ruas o mapa encontra a via, mas não o número exato.
- A ordem das paradas usa a distância em linha reta, sem considerar rios, mão única ou trânsito.

## 👤 Desenvolvimento

- Raphael Fiore

## ❤️ Objetivo

Dar ao motoboy do fixo a mesma facilidade de quem trabalha com aplicativo de delivery: menos tempo olhando comanda e mais tempo na rota.

---

**Rota de Entregas – Feito por motoboy, para motoboy.** 🏍️📦
