Welcome to the lista wiki!

import java.util.*;
public class EstruturaRepeticao {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner leia = new Scanner (System.in);
		
		//Declaração de variáveis
		double	salario,
				salarioFinal,
				somaSalario = 0,
				mediaSalario;
		
		int 	contador = 1;
		
		do{
		
			System.out.println("Para finalizar a digitação, "
								+ "digite salário igual a zero");
			System.out.println("Funcionário " + contador);
			do {
				System.out.print("Salário atual R$");
				salario = leia.nextDouble();
				
				if (salario < 0) {
					System.out.println("Valor inválido. Digite novamente. ");
				} 
			} while (salario < 0);
			
			if (salario == 0) { //Finalizar se salário nulo
				break;
			}
			
			salarioFinal = salario * 1.25;
			somaSalario = somaSalario + salarioFinal;
			
			System.out.println("Seu novo salário será R$" + salarioFinal);
			contador++;
		} while (contador < 10);
		
		if (somaSalario > 0) {
			System.out.println("Soma dos novos salários R$" + somaSalario);
			mediaSalario = somaSalario / (contador - 1);
			System.out.println("Média salárial R$" + mediaSalario);
		} else {
			System.out.println("Não existem valores possíveis. ");
		}
		
	}

}






import java.util.*;

public class ApresentaIf {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner leia = new Scanner(System.in);
		
		//Declaração de variáveis
		int numero;
		
		//Entrada de dados
		System.out.print("Digite o número: ");
		numero = leia.nextInt();
		
		//Avaliação de par ou ímpar
		if (numero % 2 == 0) {
			System.out.println("Número par!!");
		}
		
		leia.close();
	}

}






public class EstruturaRepeticaoEterna {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		int contador = 0;
		
		do {
			System.out.println(contador + 1);
			contador++;
			
			if (contador >= 5) {
				break;
			}
		} while (true);
	}
}

