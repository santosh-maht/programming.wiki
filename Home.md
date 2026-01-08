// important coding questions



import java.util.ArrayList;

public class TemperatureArray {
    public static void main(String[] args) {

        ArrayList<Integer> a=new ArrayList<>();
        a.add(10);
        a.add(5);
        a.add(2);
        a.add(7);
        a.add(8);
        a.add(7);
        ArrayList<Integer> b=new ArrayList<>();
        for (int i=0;i<a.size()-2;i++){
            int sml=a.get(i);
            for (int j=i;j<i+3;j++){
                if (sml>a.get(j)){
                    sml=a.get(j);
                }
            }
            b.add(sml);
        }
        System.out.println(b);

    }
}




//sum of Two index is equals to the key value

public class SumOfTwoIndex {
    public static void main(String[] args) {
        int []a={5,7,8,2};
        int key=10;
        int findex=0;
        int lindex=0;

        for (int i=0;i<a.length-1;i++){

            for (int j=i+1;j<a.length;j++){
                if (a[i]+a[j]==key){
                    findex=i;
                    lindex=j;
                    break;
                }
            }
        }
        System.out.println(findex);
        System.out.println(lindex);
    }
}




// nth time rotation by using Queue
import java.util.LinkedList;
import java.util.Queue;
public class RotationalArray {
    public static void main(String[] args) {
        Queue<Integer> a=new LinkedList<>();
        a.add(1);
        a.add(2);
        a.add(3);
        a.add(4);
        a.add(5);
        int n=9;
        for (int i=0;i<n%a.size();i++){
            a.add(a.remove());
        }
        System.out.println(a);
    }
}



//Longest Non Repeating  substring
mport java.util.*;

public class LongestNonRepeating {
    public static void main(String[] args) {
        String s="abcabbuijhghhdec";
        System.out.println(s.length());
        Map<Integer,String> map=new HashMap<>();
        for (int i=0;i<s.length();i++){
            for (int j=i+3;j<s.length();j++){
                String sub=s.substring(i,j);
                map.put(sub.length(),sub);
            }
        }
        System.out.println(map);
        String longest="";

        for (Map.Entry<Integer, String> entry : map.entrySet()) {
            System.out.println(entry.getKey() + " => " + entry.getValue());
            if (entry.getKey()>longest.length()){
                longest=entry.getValue();
            }
        }
        System.out.println(longest);
        System.out.println(longest.length());

    }

}






//longest Consutive Array
import java.util.ArrayList;

class CoonArr {
    public static void main(String[] args) {
        int[] a = {1, 10, 15, 2, 3, 4};

        ArrayList<Integer> longest = new ArrayList<>();
        ArrayList<Integer> current = new ArrayList<>();

        current.add(a[0]);

        for (int i = 1; i < a.length; i++) {
            if (a[i] == a[i - 1] + 1) {
                current.add(a[i]);
            } else {
                if (current.size() > longest.size()) {
                    longest = new ArrayList<>(current);
                }
                current.clear();
                current.add(a[i]);
            }
        }
        if (current.size() > longest.size()) {
            longest = current;
        }

        System.out.println(longest);
    }
}


// first non Repeating character in String


class Demo{
    public static void main(String[] args) {
        String s="aabbccaoc";
        char noRepeat=' ';

        for (int i=0;i<s.length();i++){
            char ch=s.charAt(i);
            if (s.indexOf(ch)==s.lastIndexOf(ch)){
                noRepeat=ch;
                break;
            }
        }
        System.out.println(noRepeat);
    }
}

