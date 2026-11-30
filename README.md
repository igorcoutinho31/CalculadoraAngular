# Calculadora de Médias

Aplicação em **Angular** para calcular a média de 4 notas, mostrar se o aluno foi aprovado, ficou de recuperação ou foi reprovado, e guardar o histórico dos cálculos.

## Funcionalidades

- **Calcular a média** de 4 notas, de 0 a 10 (aceita casas decimais).
- **Validar as notas**: mostra um aviso se alguma nota ficar em branco ou fora do intervalo de 0 a 10.
- **Mostrar o resultado** com o status do aluno:

  | Média | Status |
  | --- | --- |
  | 7 ou mais | Aprovado |
  | de 5 a 6,99 | Recuperação |
  | abaixo de 5 | Reprovado |

- **Histórico** de todas as médias calculadas, com as notas e o status de cada uma. Ele fica salvo no navegador (LocalStorage) e pode ser apagado.

## Páginas

| Rota | Página |
| --- | --- |
| `/` | Início, com a apresentação das funcionalidades |
| `/calculadora` | Formulário com as 4 notas |
| `/resultado/:media` | Média calculada e status do aluno |
| `/historico` | Lista das médias já calculadas |

## O que o projeto usa de Angular

- Componentes separados por página: `home`, `calculadora`, `resultado` e `historico`
- Rotas com parâmetro (`/resultado/:media`) e redirecionamento de rotas inválidas para o início
- Serviço (`MediaService`) com a regra de cálculo e o histórico, compartilhado entre as páginas
- Formulário com `ngModel` (two-way data binding)
- `@HostBinding`, `@HostListener`, `@ViewChild` e `Renderer2`
- Modelo tipado (`MediaRecord`) e `enum` para o status

## Como executar

É preciso ter o [Node.js](https://nodejs.org) instalado.

```bash
npm install
npm start
```

Depois, abra http://localhost:4200 no navegador.

## Tecnologias

Angular 19 · TypeScript · HTML · CSS
