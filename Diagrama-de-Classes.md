A imagem a seguir apresenta o diagrama de classes do sistema desenvolvido.
![image](https://github.com/Gabr1elAlbuquerque/AgendaTelefonica/assets/96128995/b9292ce7-b2be-4bb7-b627-1269241f3e0a)

## Pacotes 

### ProjetoAgendaTelefonica
Agrupa as classes de todo o projeto.

## Classes

## Program
Classe responsável pela inicialização do sistema.

### Métodos
**static void Main()**

Ponto de entrada do sistema 

## Inicio
### Atributos
**List \<Contatos> ListaDeContatos**

### Métodos
**public Inicio()**

Método construtor

**private void CarregarContatosDoJson()**

Responsável por realizar a abertura do arquivo json.

**private void CarregaLista()**

Responsável por realizar a leitura e organização dos contatos salvos.

**public void AtualizarContatos()**

Responsável por limpar a lista inicialmente e executar os métodos mencionados acima.

## Contato
### Atributos

**public string Nome;**

Referente ao nome do contato.

**public strig Email;**

Referente ao e-mail do contato.

**public List\<string> Telefones**

Referente ao telefone fixo do contato.

**public List\<string> Celulares**

Referente ao relefone celular do contato.

### Métodos

**public Contato();**

Construtor Vazio

**public Contato(string nome, string email, List\<string>telefones, List\<string>celulares);**

Construtor completo

**Entrada**
* nome: string, referente ao nome do contato
* email: string, referente ao e-mail do contato
* telefones: lista, referente ao telefone fixo do contato
* celulares: lista, referente ao telefone celular do contato

## Cadastro
### Atributos
**private Inicio inicioAux;**

Recebe um objeto da classe Inicio

### Metodos
**public Cadastro(Inicio inicio);**

Método construtor da classe Cadastro.

## MostrarContato

### Atributos

**private Contato contatoAux;**

Recebe um objeto da classe Contato

**private Inicio inicioAux;**

Recebe um objeto da classe Inicio.







