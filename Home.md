import java.util.Scanner;

public class Main
{
	public static void main(String[] args) {
	    int n;
	    int fact=1;
	    System.out.println("enter number:");
	    Scanner input = new Scanner(System.in);
	    n = input.nextInt();
	    input.close();
	    for (int i=1 ; i<=n ; i++){
	        fact = fact*i;
	    }
	    System.out.println(fact);
	   
	}
}
