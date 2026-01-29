<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guia Interativo sobre CSS</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary: #4a6fa5;
            --secondary: #166088;
            --accent: #ff7e5f;
            --light: #f8f9fa;
            --dark: #343a40;
            --success: #28a745;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }
        
        body {
            background-color: #f0f2f5;
            color: var(--dark);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 2rem 0;
            text-align: center;
            border-radius: 0 0 10px 10px;
            box-shadow: var(--shadow);
            margin-bottom: 2rem;
        }
        
        h1 {
            font-size: 2.8rem;
            margin-bottom: 0.5rem;
        }
        
        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .main-content {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .card {
            background: white;
            border-radius: 10px;
            padding: 1.5rem;
            box-shadow: var(--shadow);
            margin-bottom: 1.5rem;
        }
        
        .card h2 {
            color: var(--primary);
            border-bottom: 2px solid var(--accent);
            padding-bottom: 0.5rem;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .card h2 i {
            color: var(--accent);
        }
        
        .what-is-css ul {
            padding-left: 1.5rem;
            margin: 1rem 0;
        }
        
        .what-is-css li {
            margin-bottom: 0.5rem;
        }
        
        .demo-area {
            grid-column: 1 / span 2;
        }
        
        .code-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
            margin-top: 1rem;
        }
        
        .code-box {
            background-color: #2d2d2d;
            color: #f8f8f2;
            border-radius: 8px;
            padding: 1.5rem;
            font-family: 'Courier New', monospace;
            overflow-x: auto;
            box-shadow: var(--shadow);
        }
        
        .code-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            border-bottom: 1px solid #444;
        }
        
        .code-title {
            font-weight: bold;
            color: #ffcc00;
        }
        
        .copy-btn {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 0.4rem 0.8rem;
            border-radius: 4px;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .copy-btn:hover {
            background-color: var(--secondary);
        }
        
        .live-preview {
            background-color: white;
            border-radius: 8px;
            padding: 1.5rem;
            box-shadow: var(--shadow);
            min-height: 300px;
        }
        
        .preview-box {
            border: 2px dashed #ccc;
            padding: 2rem;
            text-align: center;
            border-radius: 8px;
            min-height: 250px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        
        .styled-element {
            background-color: var(--primary);
            color: white;
            padding: 1rem 2rem;
            border-radius: 8px;
            margin: 1rem 0;
            transition: all 0.3s;
            width: 80%;
            max-width: 400px;
        }
        
        .styled-element:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
        }
        
        .controls {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            margin-top: 1.5rem;
            justify-content: center;
        }
        
        .control-btn {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 0.7rem 1.5rem;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: bold;
        }
        
        .control-btn:hover {
            background-color: var(--secondary);
            transform: translateY(-3px);
        }
        
        .control-btn.active {
            background-color: var(--accent);
        }
        
        footer {
            text-align: center;
            padding: 2rem 0;
            margin-top: 2rem;
            border-top: 1px solid #ddd;
            color: #666;
        }
        
        .css-property {
            color: #9cdcfe;
        }
        
        .css-value {
            color: #ce9178;
        }
        
        .css-selector {
            color: #d7ba7d;
        }
        
        .css-comment {
            color: #6a9955;
        }
        
        @media (max-width: 900px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .demo-area {
                grid-column: 1;
            }
            
            .code-container {
                grid-template-columns: 1fr;
            }
            
            h1 {
                font-size: 2.2rem;
            }
        }
        
        @media (max-width: 600px) {
            .controls {
                flex-direction: column;
            }
            
            .control-btn {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1><i class="fas fa-paint-brush"></i> O que é CSS?</h1>
            <p class="subtitle">CSS (Cascading Style Sheets) é uma linguagem de estilo usada para descrever a apresentação de documentos HTML. Com o CSS, você controla cores, fontes, layouts e muito mais!</p>
        </div>
    </header>
    
    <div class="container">
        <div class="main-content">
            <div class="what-is-css card">
                <h2><i class="fas fa-info-circle"></i> O que é CSS?</h2>
                <p>CSS significa <strong>Cascading Style Sheets</strong> (Folhas de Estilo em Cascata). É uma linguagem de estilo usada para descrever a apresentação de um documento escrito em HTML ou XML.</p>
                
                <p>O CSS descreve como elementos devem ser renderizados na tela, no papel, na fala ou em outras mídias.</p>
                
                <h3><i class="fas fa-check-circle"></i> Principais vantagens do CSS:</h3>
                <ul>
                    <li><strong>Separação de conteúdo e design:</strong> O HTML cuida da estrutura, o CSS do visual</li>
                    <li><strong>Consistência:</strong> Aplicar o mesmo estilo em várias páginas</li>
                    <li><strong>Eficiência:</strong> Menos código, mais controle visual</li>
                    <li><strong>Flexibilidade:</strong> Diferentes estilos para diferentes dispositivos</li>
                    <li><strong>Manutenibilidade:</strong> Fácil de atualizar o visual de todo o site</li>
                </ul>
            </div>
            
            <div class="card">
                <h2><i class="fas fa-cogs"></i> Como funciona?</h2>
                <p>O CSS funciona através de <strong>seletores</strong> e <strong>propriedades</strong>:</p>
                
                <div class="code-box">
                    <div class="code-header">
                        <span class="code-title">Exemplo de sintaxe CSS:</span>
                    </div>
                    <pre><code><span class="css-selector">seletor</span> {
  <span class="css-property">propriedade</span>: <span class="css-value">valor</span>;
  <span class="css-property">outra-propriedade</span>: <span class="css-value">outro-valor</span>;
}</code></pre>
                </div>
                
                <p>Os seletores podem ser tags HTML, classes, IDs, atributos, e muito mais. As propriedades definem o que será estilizado e os valores definem como.</p>
            </div>
            
            <div class="demo-area card">
                <h2><i class="fas fa-play-circle"></i> Área de Demonstração Interativa</h2>
                <p>Experimente diferentes estilos CSS aplicados ao elemento abaixo. Clique nos botões para ver como o CSS altera a aparência.</p>
                
                <div class="code-container">
                    <div class="code-box">
                        <div class="code-header">
                            <span class="code-title">CSS Atual</span>
                            <button class="copy-btn" id="copyCssBtn">Copiar CSS</button>
                        </div>
                        <pre><code id="currentCss">.styled-element {
  <span class="css-property">background-color</span>: <span class="css-value">#4a6fa5</span>;
  <span class="css-property">color</span>: <span class="css-value">white</span>;
  <span class="css-property">padding</span>: <span class="css-value">1rem 2rem</span>;
  <span class="css-property">border-radius</span>: <span class="css-value">8px</span>;
  <span class="css-property">transition</span>: <span class="css-value">all 0.3s</span>;
  <span class="css-property">width</span>: <span class="css-value">80%</span>;
}</code></pre>
                    </div>
                    
                    <div class="live-preview">
                        <div class="code-header">
                            <span class="code-title">Visualização</span>
                        </div>
                        <div class="preview-box">
                            <div id="styledElement" class="styled-element">
                                <h3>Elemento Estilizado com CSS</h3>
                                <p>Este elemento está sendo estilizado pelo CSS mostrado ao lado.</p>
                                <p>Clique nos botões abaixo para alterar seu estilo!</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="controls">
                    <button class="control-btn active" data-style="default">Estilo Padrão</button>
                    <button class="control-btn" data-style="modern">Estilo Moderno</button>
                    <button class="control-btn" data-style="elegant">Estilo Elegante</button>
                    <button class="control-btn" data-style="fun">Estilo Divertido</button>
                    <button class="control-btn" data-style="dark">Tema Escuro</button>
                </div>
            </div>
            
            <div class="card">
                <h2><i class="fas fa-code"></i> Formas de usar CSS</h2>
                <p>Existem três formas principais de aplicar CSS a um documento HTML:</p>
                
                <div class="code-box">
                    <div class="code-header">
                        <span class="code-title">1. CSS Inline</span>
                    </div>
                    <pre><code>&lt;div <span class="css-property">style</span>=<span class="css-value">"color: blue; font-size: 16px;"</span>&gt;
  Texto estilizado inline
&lt;/div&gt;</code></pre>
                </div>
                
                <div class="code-box">
                    <div class="code-header">
                        <span class="code-title">2. CSS Interno (na tag &lt;style&gt;)</span>
                    </div>
                    <pre><code>&lt;style&gt;
  <span class="css-selector">.minha-classe</span> {
    <span class="css-property">color</span>: <span class="css-value">red</span>;
    <span class="css-property">font-weight</span>: <span class="css-value">bold</span>;
  }
&lt;/style&gt;</code></pre>
                </div>
                
                <div class="code-box">
                    <div class="code-header">
                        <span class="code-title">3. CSS Externo (arquivo .css separado)</span>
                    </div>
                    <pre><code>&lt;link <span class="css-property">rel</span>=<span class="css-value">"stylesheet"</span> <span class="css-property">href</span>=<span class="css-value">"estilos.css"</span>&gt;</code></pre>
                </div>
            </div>
        </div>
        
        <div class="card">
            <h2><i class="fas fa-lightbulb"></i> Dicas para aprender CSS</h2>
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem; margin-top: 1rem;">
                <div>
                    <h3><i class="fas fa-book"></i> Comece com o básico</h3>
                    <p>Entenda seletores, propriedades, valores e o modelo de caixa (box model) antes de partir para recursos mais avançados.</p>
                </div>
                <div>
                    <h3><i class="fas fa-laptop-code"></i> Pratique muito</h3>
                    <p>A melhor forma de aprender CSS é praticando. Crie projetos pequenos e vá aumentando a complexidade.</p>
                </div>
                <div>
                    <h3><i class="fas fa-mobile-alt"></i> Design responsivo</h3>
                    <p>Hoje em dia, é essencial aprender media queries e unidades flexíveis para criar sites que funcionem em todos os dispositivos.</p>
                </div>
                <div>
                    <h3><i class="fas fa-tools"></i> Use ferramentas</h3>
                    <p>Ferramentas como o Chrome DevTools são essenciais para inspecionar e debugar seu CSS.</p>
                </div>
            </div>
        </div>
    </div>
    
    <footer class="container">
        <p>Programa educativo sobre CSS - Criado para demonstrar os conceitos fundamentais de CSS</p>
        <p>CSS é uma tecnologia poderosa que transforma HTML simples em experiências visuais incríveis!</p>
        <p style="margin-top: 1rem;"><i class="fas fa-code"></i> Experimente alterar o CSS neste próprio arquivo para aprender mais!</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const styledElement = document.getElementById('styledElement');
            const currentCss = document.getElementById('currentCss');
            const copyCssBtn = document.getElementById('copyCssBtn');
            const controlButtons = document.querySelectorAll('.control-btn');
            
            // Definir os estilos CSS para cada botão
            const styles = {
                default: {
                    elementStyle: {
                        backgroundColor: '#4a6fa5',
                        color: 'white',
                        borderRadius: '8px',
                        transform: 'none',
                        boxShadow: 'none',
                        fontSize: '1rem',
                        fontWeight: 'normal',
                        fontFamily: "'Segoe UI', Tahoma, Geneva, Verdana, sans-serif",
                        border: 'none',
                        padding: '1rem 2rem'
                    },
                    cssCode: `.styled-element {
  <span class="css-property">background-color</span>: <span class="css-value">#4a6fa5</span>;
  <span class="css-property">color</span>: <span class="css-value">white</span>;
  <span class="css-property">padding</span>: <span class="css-value">1rem 2rem</span>;
  <span class="css-property">border-radius</span>: <span class="css-value">8px</span>;
  <span class="css-property">transition</span>: <span class="css-value">all 0.3s</span>;
  <span class="css-property">width</span>: <span class="css-value">80%</span>;
}`
                },
                modern: {
                    elementStyle: {
                        backgroundColor: '#17a2b8',
                        color: 'white',
                        borderRadius: '20px',
                        transform: 'none',
                        boxShadow: '0 6px 15px rgba(0, 0, 0, 0.1)',
                        fontSize: '1.1rem',
                        fontWeight: '600',
                        fontFamily: "'Helvetica Neue', Arial, sans-serif",
                        border: 'none',
                        padding: '1.5rem 2.5rem'
                    },
                    cssCode: `.styled-element {
  <span class="css-property">background-color</span>: <span class="css-value">#17a2b8</span>;
  <span class="css-property">color</span>: <span class="css-value">white</span>;
  <span class="css-property">padding</span>: <span class="css-value">1.5rem 2.5rem</span>;
  <span class="css-property">border-radius</span>: <span class="css-value">20px</span>;
  <span class="css-property">box-shadow</span>: <span class="css-value">0 6px 15px rgba(0, 0, 0, 0.1)</span>;
  <span class="css-property">font-size</span>: <span class="css-value">1.1rem</span>;
  <span class="css-property">font-weight</span>: <span class="css-value">600</span>;
  <span class="css-property">transition</span>: <span class="css-value">all 0.3s</span>;
  <span class="css-property">width</span>: <span class="css-value">80%</span>;
}`
                },
                elegant: {
                    elementStyle: {
                        backgroundColor: '#f8f9fa',
                        color: '#343a40',
                        borderRadius: '4px',
                        transform: 'none',
                        boxShadow: '0 4px 6px rgba(0, 0, 0, 0.05)',
                        fontSize: '1rem',
                        fontWeight: 'normal',
                        fontFamily: "'Georgia', serif",
                        border: '1px solid #dee2e6',
                        padding: '1.2rem 2rem'
                    },
                    cssCode: `.styled-element {
  <span class="css-property">background-color</span>: <span class="css-value">#f8f9fa</span>;
  <span class="css-property">color</span>: <span class="css-value">#343a40</span>;
  <span class="css-property">padding</span>: <span class="css-value">1.2rem 2rem</span>;
  <span class="css-property">border-radius</span>: <span class="css-value">4px</span>;
  <span class="css-property">border</span>: <span class="css-value">1px solid #dee2e6</span>;
  <span class="css-property">box-shadow</span>: <span class="css-value">0 4px 6px rgba(0, 0, 0, 0.05)</span>;
  <span class="css-property">font-family</span>: <span class="css-value">'Georgia', serif</span>;
  <span class="css-property">transition</span>: <span class="css-value">all 0.3s</span>;
  <span class="css-property">width</span>: <span class="css-value">80%</span>;
}`
                },
                fun: {
                    elementStyle: {
                        backgroundColor: '#ff7e5f',
                        color: 'white',
                        borderRadius: '50px',
                        transform: 'none',
                        boxShadow: '0 8px 20px rgba(255, 126, 95, 0.3)',
                        fontSize: '1.2rem',
                    
