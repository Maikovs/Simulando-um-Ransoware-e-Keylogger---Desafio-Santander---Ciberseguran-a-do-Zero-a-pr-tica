# Simulando-um-Ransoware-e-Keylogger---Desafio-Santander---Ciberseguran-a-do-Zero-a-pr-tica
Simulando um Ransoware e Keylogger - Desafio Santander - Cibersegurança do Zero a prática

Projeto desenvolvido em Python com o objetivo de simular, em um ambiente controlado e seguro, o funcionamento de um ransomware para fins educacionais e de estudo em cibersegurança.

O projeto demonstra conceitos de criptografia de arquivos, geração de mensagens simuladas de resgate e recuperação dos arquivos por meio de descriptografia.

# Objetivo

Compreender o funcionamento básico de ataques do tipo ransomware, explorar conceitos de criptografia e recuperação de dados e reforçar a importância de medidas de proteção contra ameaças cibernéticas.

# Código Ransomware simulado

from cryptography.fernet import Fernet
from pathlib import Path

## Diretório exclusivo para os arquivos de teste
DIRETORIO_TESTE = Path(__file__).parent / "test_files"
ARQUIVO_CHAVE = Path(__file__).parent / "chave.key"


## 1. Gerar uma chave de criptografia e salvar
def gerar_chave():
    chave = Fernet.generate_key()

    with open(ARQUIVO_CHAVE, "wb") as chave_file:
        chave_file.write(chave)

    print("[+] Chave gerada com sucesso!")


## 2. Carregar a chave salva
def carregar_chave():
    with open(ARQUIVO_CHAVE, "rb") as chave_file:
        return chave_file.read()


## 3. Criptografar um único arquivo de teste
def criptografar_arquivo(arquivo, chave):
    f = Fernet(chave)

    with open(arquivo, "rb") as file:
        dados = file.read()

    dados_criptografados = f.encrypt(dados)

    # Cria uma cópia criptografada, preservando o original
    arquivo_saida = Path(str(arquivo) + ".locked")

    with open(arquivo_saida, "wb") as file:
        file.write(dados_criptografados)

    print(f"[+] Arquivo de teste criptografado: {arquivo_saida.name}")


## 4. Encontrar arquivos de teste
def encontrar_arquivos(diretorio):
    lista = []

    diretorio = Path(diretorio).resolve()

    if not diretorio.is_dir():
        raise FileNotFoundError("Diretório de teste não encontrado!")

    # Somente arquivos .txt diretamente na pasta de laboratório
    for arquivo in diretorio.glob("*.txt"):
        if arquivo.is_file():
            lista.append(arquivo)

    return lista


## 5. Descriptografar um arquivo de teste
def descriptografar_arquivo(arquivo, chave):
    f = Fernet(chave)

    with open(arquivo, "rb") as file:
        dados = file.read()

    dados_originais = f.decrypt(dados)

    nome_original = Path(arquivo).name.removesuffix(".locked")
    arquivo_saida = DIRETORIO_TESTE / f"restaurado_{nome_original}"

    with open(arquivo_saida, "wb") as file:
        file.write(dados_originais)

    print(f"[+] Arquivo restaurado: {arquivo_saida.name}")


## 6. Mensagem de simulação
def criar_mensagem_resgate():
    mensagem = DIRETORIO_TESTE / "LEIA-ME-SIMULACAO.txt"

    with open(mensagem, "w", encoding="utf-8") as file:
        file.write("SIMULACAO DE RANSOMWARE\n")
        file.write("Este é um projeto educacional.\n")
        file.write("Arquivos fictícios foram utilizados no teste.\n")
        file.write("Nenhum pagamento é solicitado.\n")
        file.write("Utilize a chave local para realizar a recuperação.\n")

    print("[+] Mensagem demonstrativa criada!")


## 7. Execução principal
def main():
    DIRETORIO_TESTE.mkdir(exist_ok=True)

    arquivos = encontrar_arquivos(DIRETORIO_TESTE)

    if not arquivos:
        print("[-] Nenhum arquivo .txt encontrado na pasta test_files.")
        return

    gerar_chave()
    chave = carregar_chave()

    for arquivo in arquivos:
        criptografar_arquivo(arquivo, chave)

    criar_mensagem_resgate()

    print("\n[+] Simulação concluída com sucesso!")


## 8. Recuperação dos arquivos
def recuperar_arquivos():
    chave = carregar_chave()

    arquivos = list(DIRETORIO_TESTE.glob("*.locked"))

    if not arquivos:
        print("[-] Nenhum arquivo criptografado encontrado.")
        return

    for arquivo in arquivos:
        descriptografar_arquivo(arquivo, chave)

    print("\n[+] Recuperação concluída!")


if __name__ == "__main__":
    main()


# Código Keylogger simulado


import tkinter as tk
from datetime import datetime
from pathlib import Path

## 1. Definir o arquivo onde os registros serão salvos
arquivo_log = Path("teclas_registradas.txt")


## 2. Registrar o texto digitado
def salvar_texto():
    texto = campo.get("1.0", "end-1c")

    if not texto.strip():
        status.config(text="Digite alguma coisa primeiro.")
        return

    horario = datetime.now().strftime("%d/%m/%Y %H:%M:%S")

    with open(arquivo_log, "a", encoding="utf-8") as f:
        f.write(f"[{horario}] {texto}\n")

    status.config(text="Texto registrado com sucesso!")
    campo.delete("1.0", tk.END)


## 3. Limpar os registros salvos
def limpar_log():
    if arquivo_log.exists():
        arquivo_log.write_text("", encoding="utf-8")

    status.config(text="Registros apagados.")


## 4. Criar a janela principal
janela = tk.Tk()
janela.title("Keylogger Simulator")
janela.geometry("550x400")
janela.configure(bg="#172033")


## 5. Título da aplicação
titulo = tk.Label(
    janela,
    text="Keylogger Simulator",
    font=("Arial", 18, "bold"),
    bg="#172033",
    fg="#60A5FA"
)
titulo.pack(pady=20)


## 6. Descrição da aplicação
descricao = tk.Label(
    janela,
    text="Digite um texto na caixa abaixo para testar o registro.",
    bg="#172033",
    fg="white"
)
descricao.pack(pady=5)


## 7. Campo para digitação de texto
campo = tk.Text(
    janela,
    width=55,
    height=10,
    font=("Arial", 11)
)
campo.pack(pady=15)


## 8. Botão para salvar o registro
botao_salvar = tk.Button(
    janela,
    text="Salvar registro",
    command=salvar_texto,
    width=20,
    bg="#2563EB",
    fg="white"
)
botao_salvar.pack(pady=5)


## 9. Botão para limpar os registros
botao_limpar = tk.Button(
    janela,
    text="Limpar registros",
    command=limpar_log,
    width=20,
    bg="#DC2626",
    fg="white"
)
botao_limpar.pack(pady=5)


## 10. Mostrar mensagens na tela
status = tk.Label(
    janela,
    text="Aguardando...",
    bg="#172033",
    fg="#93C5FD"
)
status.pack(pady=10)


## 11. Manter a aplicação aberta
janela.mainloop()


# Considerações finais e conscientização 

O desenvolvimento deste projeto me permitiu entender melhor o funcionamento de algumas ameaças digitais e a importância das práticas de segurança da informação.

Além de conhecer como esses programas funcionam, é fundamental compreender como preveni-los e proteger os dados contra possíveis ataques.

Para reduzir os riscos relacionados a essas ameaças, algumas medidas de segurança eu acredito que são fundamentais:

### Um bom Antivírus

Manter um antivírus atualizado ajuda a identificar, bloquear e remover arquivos maliciosos antes que eles causem danos ao sistema.

### Firewall e regras

O firewall monitora as conexões de rede e ajuda a bloquear comunicações não autorizadas, reduzindo possíveis riscos de invasões.

### Backups em dia

Manter cópias de segurança dos arquivos é uma das principais formas de proteção contra ransomware. O ideal é possuir backups atualizados, armazenados separadamente do computador principal.

### Atualizações diárias do sistema

Manter o sistema operacional e os programas atualizados ajuda a corrigir vulnerabilidades que poderiam ser exploradas por códigos maliciosos.
