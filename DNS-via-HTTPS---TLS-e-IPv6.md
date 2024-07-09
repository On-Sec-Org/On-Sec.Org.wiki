# Configuração de DNS via HTTPS e IPv6

## Introdução

Os servidores DNS do Observatório Nacional de Segurança Cibernética oferecem proteção robusta contra ameaças cibernéticas, como phishing e malware, e são atualizados constantemente para garantir uma defesa eficaz. Esta página fornece um guia detalhado para configurar esses servidores DNS em navegadores, smartphones e roteadores caseiros.

## Funcionamento do DNS via HTTPS

DNS over HTTPS (DoH) é um protocolo para executar a resolução remota de Sistema de Nomes de Domínio (DNS) através do protocolo HTTPS. Este método melhora a privacidade e a segurança do usuário, impedindo que observadores de rede vejam as consultas DNS.

## Funcionamento do DNS via IPv6

IPv6 é a versão mais recente do Protocolo de Internet (IP) e fornece um número significativamente maior de endereços IP disponíveis. A configuração do DNS via IPv6 em roteadores permite uma resolução de nomes de domínio mais eficiente e segura.

## Configuração de DNS via HTTPS nos Principais Navegadores

### Google Chrome

1. Abra o Google Chrome.
2. Digite `chrome://settings/security` na barra de endereço e pressione Enter.
3. Role para baixo até a seção "Usar DNS seguro" e ative a opção.
4. Selecione "Escolher outro provedor" e insira a seguinte URL:
https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
<button onclick="copyToClipboard('https://ww2a0w3n9d.cloudflare-gateway.com/dns-query')">Clique para copiar</button>

### Mozilla Firefox

1. Abra o Mozilla Firefox.
2. Digite `about:preferences#general` na barra de endereço e pressione Enter.
3. Role para baixo até a seção "Configurações de rede" e clique em "Configurações...".
4. Ative a opção "Ativar DNS sobre HTTPS".
5. No menu suspenso, selecione "Personalizado" e insira a seguinte URL:
https://ww2a0w3n9d.cloudflare-gateway.com/dns-query

<button onclick="copyToClipboard('https://ww2a0w3n9d.cloudflare-gateway.com/dns-query')">Clique para copiar</button>

### Microsoft Edge

1. Abra o Microsoft Edge.
2. Digite `edge://settings/privacy` na barra de endereço e pressione Enter.
3. Role para baixo até a seção "Segurança" e ative a opção "Use DNS seguro para especificar como procurar o endereço da rede".
4. Selecione "Escolher um provedor de serviço" e insira a seguinte URL:

https://ww2a0w3n9d.cloudflare-gateway.com/dns-query

<button onclick="copyToClipboard('https://ww2a0w3n9d.cloudflare-gateway.com/dns-query')">Clique para copiar</button>

## Configuração de DNS via HTTPS em Smartphones

### Android

1. Abra as configurações do seu dispositivo Android.
2. Vá para "Rede e Internet" > "Avançado" > "DNS privado".
3. Selecione "Nome do host do provedor DNS privado" e insira a seguinte URL:

https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
<button onclick="copyToClipboard('https://ww2a0w3n9d.cloudflare-gateway.com/dns-query')">Clique para copiar</button>
4. Toque em "Salvar".

### iOS

1. Abra as configurações do seu dispositivo iOS.
2. Vá para "Wi-Fi" e toque no ícone "i" ao lado da rede Wi-Fi à qual você está conectado.
3. Toque em "Configurar DNS" e selecione "Manual".
4. Adicione o seguinte endereço:

https://ww2a0w3n9d.cloudflare-gateway.com/dns-query

<button onclick="copyToClipboard('https://ww2a0w3n9d.cloudflare-gateway.com/dns-query')">Clique para copiar</button>
5. Toque em "Salvar".

## Configuração de DNS via IPv6 nos Principais Roteadores Caseiros

### Roteadores TP-Link

1. Acesse o painel de administração do roteador através do navegador (geralmente `http://192.168.0.1` ou `http://192.168.1.1`).
2. Faça login com suas credenciais.
3. Vá para "Avançado" > "Rede" > "Internet".
4. Encontre a seção "DNS" e insira o seguinte endereço IPv6:
2a06:98c1:54::16:9c8d

<button onclick="copyToClipboard('2a06:98c1:54::16:9c8d')">Clique para copiar</button>
5. Salve as configurações e reinicie o roteador.

### Roteadores D-Link

1. Acesse o painel de administração do roteador através do navegador (geralmente `http://192.168.0.1` ou `http://192.168.1.1`).
2. Faça login com suas credenciais.
3. Vá para "Configurações" > "Configurações de Internet".
4. Encontre a seção "DNS IPv6" e insira o seguinte endereço IPv6:
2a06:98c1:54::16:9c8d

<button onclick="copyToClipboard('2a06:98c1:54::16:9c8d')">Clique para copiar</button>
5. Salve as configurações e reinicie o roteador.

### Roteadores Linksys

1. Acesse o painel de administração do roteador através do navegador (geralmente `http://192.168.0.1` ou `http://192.168.1.1`).
2. Faça login com suas credenciais.
3. Vá para "Configurações" > "Configurações de Rede".
4. Encontre a seção "DNS IPv6" e insira o seguinte endereço IPv6:
2a06:98c1:54::16:9c8d

<button onclick="copyToClipboard('2a06:98c1:54::16:9c8d')">Clique para copiar</button>
5. Salve as configurações e reinicie o roteador.

## Conclusão

Configurar os servidores DNS do Observatório Nacional de Segurança Cibernética em seus dispositivos e roteadores ajuda a proteger contra ameaças cibernéticas e melhora a privacidade online. Siga os passos acima para configurar facilmente o DNS via HTTPS e IPv6.

Para mais informações ou ajuda, entre em contato através do e-mail [contato@on-sec.org](mailto:contato@on-sec.org).

<script>
function copyToClipboard(text) {
navigator.clipboard.writeText(text).then(function() {
 alert('Copiado para a área de transferência');
}, function(err) {
 console.error('Erro ao copiar para a área de transferência: ', err);
});
}
</script>


