count even odd with min max
import java.util.Scanner;
public class Main
{
	public static void main(String[] args) {
		Scanner sc=new Scanner(System.in);
		int n=sc.nextInt();
		int[] arr =new int[n];
		for(int i=0;i<n;i++) {
			arr[i]=sc.nextInt();
			}
		int evencount=0;
		int oddcount=0;
		for(int i=0;i<n;i++) {
			if(arr[i]%2==0) {
				evencount++;
			}
			else {
				oddcount++;
			}
		}
		if(evencount>oddcount) {
			System.out.print(evencount-oddcount);
		}else {
			System.out.println(oddcount-evencount);
		}
}}
-------------------------------------
--------------------find 2 biggest elements in array and add -------
import java.util.Scanner;
public class Main
{
	public static void main(String[] args) {
	//	System.out.println("Hello World");
	Scanner sc= new Scanner(System.in);
	int n=sc.nextInt();
		int[] arr =new int[n];
		for(int i=0;i<n;i++) {
			arr[i]=sc.nextInt();
			}
			int max=0;
			for(int i=0;i<n;i++){
			    if(arr[i]>max){
			        max=arr[i];
			    }
			    
			}
			int smax=0;
			for(int i=0;i<n;i++){//if(idx!=i && arr[i]>max)
			    if(arr[i]!=max && arr[i]>smax){
			        smax=arr[i];
			    }
			}
			System.out.print(max+" "+smax+" "+(max+smax));}}
------------------
----------------count 2 valuses pai2---- sum
import java.util.Scanner;
public class Main
{
	public static void main(String[] args) {
		Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
		int[] arr =new int[n];
		for(int i=0;i<n;i++) {
			arr[i]=sc.nextInt();
			}
			int sum=0;
			for(int i=0;i<n;i=i+2){
			    if(i%2==0){
			        sum=sum+arr[i];
			    }
			}
			
			System.out.print(sum);
	}}
-----------------------count 1 2,1-3,1,4----- count all with 1 st index
import java.util.Scanner;
public class Main
{
	public static void main(String[] args) {
		Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
		int[] arr =new int[n];
		for(int i=0;i<n;i++) {
			arr[i]=sc.nextInt();
			}
			int num=sc.nextInt();
			int cnt=0;
			for(int i=0;i<n;i++){
			    if(arr[i]==num){
			        cnt++;
			    }
			}
			System.out.print(cnt);
    }
}
-------min max in array-----
public class Main
{
	public static void main(String[] args) {
		Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
		int[] arr =new int[n];
		for(int i=0;i<n;i++) {
			arr[i]=sc.nextInt();
			}
			int min=arr[0];
			for(int i=1;i<n;i++){
			    if(arr[i]<min){
			        min=arr[i];
			        
			    }
			}
			System.out.print(min);
			}
	}
