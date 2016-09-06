int num;
String par = "";

max = Integer.parseInt(jTextField1.getText());
min = Integer.parseInt(jTextField2.getText());
for (num = min; num <= max; num++) {
   if (num % 2 == 0) {
       par +=  num + ", ";
   }
}

System.out.println("Os numeros pares  sÃo: " + par);