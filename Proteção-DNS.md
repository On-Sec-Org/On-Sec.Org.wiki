# Proteção DNS

## Introdução

Ao utilizar nossos servidores DNS, você estará protegido contra as principais ameaças cibernéticas, além de receber proteção rápida e eficaz contra novas ameaças que surgirem. Nossos servidores são constantemente atualizados e monitorados, garantindo uma defesa robusta contra ataques como phishing, malware e outras formas de cibercrime.

Além disso, o uso de nossos servidores DNS contribui para a análise e monitoramento do nível de ameaças a nível nacional, permitindo identificar rapidamente padrões de ataque e tendências emergentes, ajudando a reforçar a segurança digital do país como um todo.

> 🔒 **Privacidade:** Nenhuma informação pessoal é coletada e todos os logs são destruídos em 24 horas, assegurando que seus dados permaneçam seguros e confidenciais.

**Powered by [Cloudflare](https://www.cloudflare.com)**

---

## Endereços DNS

### DNS para Navegadores e Smartphones — HTTPS (DoH)

```
https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
```

### DNS para Roteadores — IPv6

```
2a06:98c1:54::16:9c8d
```

---

## Guia de Configuração

### Navegadores

#### Google Chrome

1. Acesse `chrome://settings/security` na barra de endereço.
2. Role até **"Usar DNS seguro"** e ative a opção.
3. Selecione **"Escolher outro provedor"** e insira:
   ```
   https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
   ```

#### Mozilla Firefox

1. Acesse `about:preferences#privacy` na barra de endereço.
2. Role até **"DNS sobre HTTPS"**, selecione **"Proteção máxima"** e clique em **"Personalizado"**.
3. Insira:
   ```
   https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
   ```

#### Microsoft Edge

1. Acesse `edge://settings/privacy` na barra de endereço.
2. Role até **"Segurança"** e ative **"Usar DNS seguro"**.
3. Selecione **"Escolher um provedor de serviço"** e insira:
   ```
   https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
   ```

---

### Smartphones

#### Android

1. Vá em **Configurações > Rede e Internet > Avançado > DNS privado**.
2. Selecione **"Nome do host do provedor DNS privado"** e insira:
   ```
   https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
   ```
3. Toque em **Salvar**.

#### iOS

1. Vá em **Configurações > Wi-Fi** e toque no ícone **"i"** ao lado da rede conectada.
2. Toque em **"Configurar DNS"** e selecione **"Manual"**.
3. Adicione o endereço:
   ```
   https://ww2a0w3n9d.cloudflare-gateway.com/dns-query
   ```
4. Toque em **Salvar**.

---

### Roteadores (IPv6)

#### TP-Link

1. Acesse o painel em `http://192.168.0.1` ou `http://192.168.1.1`.
2. Vá em **Avançado > Rede > Internet**.
3. Na seção **DNS**, insira:
   ```
   2a06:98c1:54::16:9c8d
   ```
4. Salve e reinicie o roteador.

#### D-Link

1. Acesse o painel em `http://192.168.0.1` ou `http://192.168.1.1`.
2. Vá em **Configurações > Configurações de Internet**.
3. Na seção **DNS IPv6**, insira:
   ```
   2a06:98c1:54::16:9c8d
   ```
4. Salve e reinicie o roteador.

#### Linksys

1. Acesse o painel em `http://192.168.0.1` ou `http://192.168.1.1`.
2. Vá em **Configurações > Configurações de Rede**.
3. Na seção **DNS IPv6**, insira:
   ```
   2a06:98c1:54::16:9c8d
   ```
4. Salve e reinicie o roteador.

---

Para mais informações ou ajuda, entre em contato através do e-mail [contato@on-sec.org](mailto:contato@on-sec.org).