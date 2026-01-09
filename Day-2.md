//reverae of an array``

public class ReverseOfNumber {
    public static void main(String[] args) {
        int n=21992;
        int rev=0;
        while (n>0){
            int rem=n%10;
            rev=rev*10+rem;
            n/=10;
        }
        System.out.println(rev);
    }
}


class Fibonacci {
    public static void main(String[] args) {
        System.out.println(fibonacci(5));
    }
    public static long fibonacci(int n){
        if (n==0){
            return 1;
        }
        return n* fibonacci(n-1);
    }

}


class GCD{
    public static void main(String[] args) {
        int n1=36;
        int n2=12;
        int gcd=1;
        for (int i=1;i<=n1 && i<=n2;i++){
            if (n1%i==0 && n2%i==0){
                gcd=i;
            }
        }
        System.out.println(gcd);
        int hcf=(n1+n2)/gcd;
        System.out.println(hcf);
    }
}



class PerfectNumber{
    public static void main(String[] args) {
        int n=28;
        int sum=0;
        for (int i=1;i<=n/2;i++){
            if (n%i==0){
                sum+=i;
            }
        }

       if(sum==n)
           System.out.println("Perfect Number");
       else
           System.out.println("Not a Perfect Number");
    }
}




class Anagram{
    public static void main(String[] args) {
        String s1="keep";
        String s2="peek";
        System.out.println(isAnagram(s1,s2));
    }
    public static boolean isAnagram(String  n1,String n2){
        if (n1.length()!=n2.length())
            return false;
        if (n1.length()==0 && n2.length()==0)
            return true;
        char ch=n1.charAt(0);

            n1=n1.replace(ch+"","");
            n2=n2.replace(ch+"","");
       return isAnagram(n1,n2);

    }
}






//  Write code Check if the given string is Palindrome or not
class Pallendrom{
    public static void main(String[] args) {
        String s="malylam";

        System.out.println(isPallendrom(s));

    }
    public static boolean isPallendrom(String s){
        int i=0;
        int j=s.length()-1;
        char[] ch=s.toCharArray();
        while (i<j){
            if (ch[i]!=ch[j])
                return false;
            i++;
            j--;
        }
        return true;
    }

}






// Write code to Calculate frequency of characters in a string
class  Frequency{
    public static void main(String[] args) {
        String s="hello";
        char[] ch= s.toCharArray();
        for (int i=0;i<s.length();i++){
            if (ch[i]==' ')
                continue;
            int count=1;
            for (int j=i+1;j<s.length();j++){
                if (ch[i]==ch[j]) {
                    count++;
                    ch[j]=' ';
                }
            }
            System.out.println(ch[i]+" occurs "+count+" times");
        }


    }
}





