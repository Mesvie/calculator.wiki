##계산기[if문]

```
package gsg;

import java.util.Scanner;

public class Gsg1 {

	public static void main(String[] args) {

Scanner s = new Scanner(System.in);
		
		int a;
		int b;
		
		String q = "";
		
		
		System.out.println("첫번째 숫자를 입력하세요.");
		a = s.nextInt();
		
		System.out.println("계산식 (+,-,*,/)을 입력하세요.");
		q = s.next();
		
		System.out.println("두번째 숫자를 입력하세요.");
		b = s.nextInt();
		
		if(q.equals("+")) {
			System.out.println(a+"+"+b+"="+(a+b));
		}else if(q.equals("-")) {
			System.out.println(a+"-"+b+"="+(a-b));
		}else if(q.equals("*") ) {
			System.out.println(a+"*"+b+"="+(a*b));
		}else if(q.equals("/")) {
			System.out.println(a+"/"+b+"="+(a/b));
		}else if(q.equals("%") ) {
			System.out.println(a+"%"+b+"="+(a%b));
		}else {
			System.out.println("잘못된 값 입니다.");
		}
		
	}//End class

}//End main

```