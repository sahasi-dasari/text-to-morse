// text-to-morse
<!-- A C++ program that converts text into Morse code. -->
#include<iostream>
using namespace std;

int main(){
    string str;
    cout<<"enter word for morse: ";
    getline(cin,str);
    char ch;
    for(int i=0;i<=str.length()- 1;i++){
        ch=str[i];
        if(ch==' '){
            cout<<" ";
        }
        switch (ch)
        {
        case 'a':
            cout<<"._ ";
            break;
        case 'b':
            cout<<"_... ";
            break;
        case 'c':
            cout<<"_._. ";
            break;
        case 'd':
            cout<<"_..";
            break;
        case 'e':
            cout<<". ";
            break;
        case 'f':
            cout<<"..__. ";
            break;
        case 'g':
            cout<<"__. ";
            break;
        case 'h':
            cout<<".... ";
            break;
        case 'i':
            cout<<".. ";
            break;
        case 'j':
            cout<<".___ ";
            break;
        case 'k':
            cout<<"_._ ";
            break;
        case 'l':
            cout<<"._.. ";
            break;
        case 'm':
            cout<<"__ ";
            break;
        case 'n':
            cout<<"_. ";
            break;
        case 'o':
            cout<<"___ ";
            break;
        case 'p':
            cout<<".__. ";
            break;
        case 'q':
            cout<<"__._ ";
            break;
        case 'r':
            cout<<"._. ";
            break;
        case 's':
            cout<<"... ";
            break;
        case 't':
            cout<<"_ ";
            break;
        case 'u':
            cout<<".._ ";
            break;
        case 'v':
            cout<<"..._ ";
            break;
        case 'w':
            cout<<".__ ";
            break;
        case 'x':
            cout<<"_.._ ";
            break;
        case 'y':
            cout<<"_.__ ";
            break;
        case 'z':
            cout<<"__.. ";
            break;
        
        default:
            break;
        }
    }


    
}