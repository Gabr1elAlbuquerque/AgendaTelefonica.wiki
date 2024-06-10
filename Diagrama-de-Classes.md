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
List \<Contatos> ListaDeContatos

### Métodos
**public Inicio()**

Método construtor

**private void CarregarContatosDoJson()**

Responsável por realizar a abertura do arquivo json.

**private void CarregaLista()**

Responsável por realizar a leitura e organização dos contatos salvos.

**public void AtualizarContatos()**

Responsável por limpar a lista inicialmente e executar os métodos mencionados acima.










