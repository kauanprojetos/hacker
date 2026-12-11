# PROJECT: HACKER EVOLUTION

PWA local para Windows e iPhone. Não exige servidor próprio, conta ou banco de dados remoto.

## Conteúdo
- Dashboard com XP, nível, patente e sequência.
- Missões diárias, semanais e únicas, com edição, exclusão e XP.
- Roadmap de fundamentos até Red Team.
- Portfólio de projetos.
- Diário de estudos.
- Controle local de receitas, despesas e aportes na reserva.
- Conquistas e revisão semanal.
- Exportação e importação de backup JSON.
- Cache offline via Service Worker.

## Como testar no Windows
1. Extraia a pasta.
2. Abra um terminal dentro dela.
3. Execute `python -m http.server 8000`.
4. Abra `http://localhost:8000` no Chrome ou Edge.
5. Use o ícone de instalação na barra de endereço ou menu do navegador.

## Como instalar no Android
1. Publique a pasta em uma hospedagem estática gratuita com HTTPS (por exemplo, GitHub Pages).
2. Abra o endereço HTTPS no Chrome do Android.
3. Use o menu ⋮ > Instalar aplicativo ou Adicionar à tela inicial.

## Como instalar no iPhone
Uma PWA precisa ser servida por HTTPS para instalação e funcionamento offline. Não basta abrir o arquivo `index.html` diretamente.
1. Publique o conteúdo desta pasta em uma hospedagem estática gratuita com HTTPS (por exemplo, GitHub Pages).
2. Abra o endereço HTTPS no Safari.
3. Toque em Compartilhar > Adicionar à Tela de Início.
4. Abra pelo ícone criado. Depois da primeira carga, os arquivos principais ficam em cache para uso offline.

## Dados e privacidade
- O aplicativo grava dados em `localStorage` do navegador, neste dispositivo.
- Windows e iPhone terão bases separadas. Não há sincronização automática.
- Limpar dados do site/navegador pode apagar o progresso.
- Exporte backups regularmente em cada dispositivo e guarde-os em local seguro.
- O cache offline guarda os arquivos do app, não substitui backup dos dados.

## Observações
- A fonte Manrope/DM Mono é carregada de Google Fonts quando há internet; sem internet, fontes locais do sistema são usadas.
- XP e missões são um mecanismo motivacional, não uma medida científica de produtividade.
- O painel financeiro é um registro simples, não uma integração bancária ou recomendação de investimento.


## Calendário 2027 e lembretes

O app inclui calendário de 2027 com feriados nacionais, feriado estadual de São Paulo, datas comemorativas e agendamentos pessoais. É possível cadastrar estudos, provas, treinos e compromissos com horário e antecedência do aviso. Os eventos ficam salvos localmente e entram no backup JSON.

**Notificações:** permita as notificações no navegador. Os lembretes são verificados enquanto o app está aberto e ao retornar para ele. Notificações pontuais com o app totalmente fechado não são garantidas por uma PWA local; para isso seria necessário configurar um serviço de notificações push e um servidor. O calendário também sinaliza pontos facultativos como referências, pois podem depender de portaria, órgão ou município.


## Segurança e limites

- Dados ficam no `localStorage` deste navegador e não são criptografados. Qualquer pessoa com acesso ao perfil desbloqueado do navegador pode ver ou alterar esses dados.
- Importe somente backups que você mesmo exportou ou cuja origem você confia. Os campos importados são validados e textos são escapados antes de entrar na interface.
- Backups podem conter informações pessoais. Guarde-os em local privado e não os publique no repositório.
- Notificações do calendário são verificadas enquanto o aplicativo está aberto ou quando volta ao primeiro plano. Não há garantia de alerta com o aplicativo totalmente fechado; isso exigiria push e infraestrutura adicional.
- Para testar no próprio computador, use `python -m http.server 8000 --bind 127.0.0.1` (Educação Física pode usar `8001`). Isso limita o servidor de desenvolvimento ao próprio computador.
- O servidor Python é apenas para desenvolvimento local. Para instalar como PWA em outros dispositivos, publique por HTTPS.
