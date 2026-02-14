📄 Documentação do Projeto – Portfólio Front-End

    Este projeto consiste em um site de portfólio pessoal desenvolvido utilizando HTML5, CSS3 e JavaScript puro (Vanilla JS). A aplicação foi estruturada com foco em organização, responsividade, clareza visual e boas práticas de desenvolvimento front-end.

🧱 Estrutura HTML

    O arquivo index.html segue uma organização semântica utilizando as tags <header>, <main>, <section> e <footer>, facilitando leitura, manutenção e SEO.

    O <header> contém a navegação fixa com menu responsivo. As âncoras utilizam IDs correspondentes às seções da página (#sobre, #servicos, etc.), permitindo navegação com rolagem suave através da propriedade scroll-behavior: smooth.

    O <main> é dividido em seis seções principais:

    Início (Hero Section): área de destaque com título, descrição e botão de chamada para ação.

    Sobre: apresenta descrição profissional e imagem.

    Serviços: exibe cards com ícones e descrições.

    Vantagens (Design Responsivo): destaca a adaptação para múltiplos dispositivos.

    Portfólio: mostra projetos com imagem, descrição e link externo.

    Contato: formulário estruturado com validação HTML nativa (required).

    O <footer> finaliza a página com informações de copyright.

🎨 Estrutura CSS

    O CSS utiliza variáveis declaradas em :root, facilitando manutenção e padronização de cores. O layout é construído principalmente com Flexbox, garantindo alinhamento eficiente e adaptabilidade.

    Principais características:

    Sistema de container centralizado com largura máxima.

    Cards com box-shadow e hover effects.

    Menu fixo com position: fixed e controle de z-index.

    Layout responsivo via @media (max-width: 768px).

    No modo mobile, o menu é transformado em painel lateral controlado via classe .active, aplicada dinamicamente pelo JavaScript.

⚙️ Estrutura JavaScript

    O arquivo JavaScript executa após o carregamento do DOM utilizando:

    document.addEventListener('DOMContentLoaded', function() {})


    Ele implementa:

    Alternância do menu mobile via classList.toggle().

    Fechamento automático do menu ao clicar em um link.

    Manipulação simples e direta do DOM sem dependência de bibliotecas externas.

    A abordagem mantém o projeto leve, performático e fácil de entender.

📱 Responsividade

    A adaptação para dispositivos menores reorganiza:

    Layout em coluna nas seções "Sobre" e "Vantagens"

    Menu transformado em overlay lateral

    Ajuste de tamanhos de fonte e imagens

    Essa estratégia garante boa experiência de usuário em diferentes resoluções.

🎯 Considerações Técnicas

    O projeto prioriza:

    Código limpo e organizado

    Separação clara entre estrutura, estilo e comportamento

    Boa legibilidade

    Fácil manutenção e expansão futura

    A base atual permite futuras melhorias como integração com backend, animações mais avançadas, SEO estruturado e implementação de modo escuro.