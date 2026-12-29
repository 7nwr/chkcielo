# chkcielo

[English](#english) | [Português](#português)

---

## English

Optimized Python scripts for credit card validation via the Cielo payment gateway. Developed for educational purposes and fully customizable, allowing for technical analysis of transaction flows and API responses within WooCommerce environments.

### Structure

- `checker.py` — Main script logic, request handling, and result processing
- `gg_live.txt` — Output log file for approved cards (auto-generated)
- `requirements.txt` — (Optional) Python dependencies list

### Requirements

- Python 3.x
- Libraries: requests, beautifulsoup4, colorama

### Installation

Install the necessary dependencies:

```bash
pip install requests beautifulsoup4 colorama
```

### Usage

1. Prepare your card list in the format: number|month|year|cvv (e.g., 1234567890123456|12|25|123).
2. Run the script:
```bash
python checker.py
```

3. Enter the filename of your card list when prompted.

### Configuration

The script is highly adaptable. To target specific stores:
- URLs: Replace empty strings '' in requests.post() and requests.get() with actual endpoints.
- Headers: Adjust cookies and User-Agents to match the target store's session requirements.
- Payloads: Modify the transaction amount (default R$21.87) and product ID in the data and params dictionaries.

### Output

- Green: Approved cards (logged to gg_live.txt).
- Red: Declined cards.
- Yellow: Connection or API processing errors.

---
## Português

Script em Python otimizados para validação de cartões de crédito via gateway de pagamento Cielo. Desenvolvido para fins educacionais e totalmente customizável, permitindo a análise técnica de fluxos de transação e resposta de APIs em ambientes WooCommerce.

### Estrutura

- `checker.py` — Lógica principal, tratamento de requisições e processamento de resultados
- `gg_live.txt` — Arquivo de registro de cartões aprovados (gerado automaticamente)
- `requirements.txt` — (Opcional) Lista de dependências do Python

### Requisitos

- Python 3.x
- Bibliotecas: requests, beautifulsoup4, colorama

### Instalação

Instale as dependências necessárias:

```bash
pip install requests beautifulsoup4 colorama
```

### Uso

1. Prepare sua lista de cartões no formato: numero|mes|ano|cvv (ex: 1234567890123456|12|25|123).
2. Execute o script:

```bash
python checker.py
```

3. Insira o nome do arquivo da lista quando solicitado.

### Configuração

O script é altamente adaptável. Para alterar o alvo ou parâmetros:
- URLs: Substitua as strings vazias '' nos métodos requests.post() e requests.get() pelos endpoints reais.
- Headers: Ajuste os cookies e User-Agents conforme a necessidade da loja específica.
- Payloads: Modifique o valor da transação (padrão R$21,87) e o ID do produto nos dicionários data e params.

### Saída

- Verde: Cartões aprovados (registrados em gg_live.txt).
- Vermelho: Cartões reprovados.
- Amarelo: Erros de conexão ou processamento da API.

---
## License / Licença

Licensed under the [MIT License](LICENSE).
