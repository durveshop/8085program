1. Sum of 1st 100 no.s




Private Sub clear_Click().                   
output.Text = " ".                 
End Sub.          
Private Sub exit_Click().          
Dim d As Variant.         
d = MsgBox("do you want to exit",         vbYesNo + vbQuestion, "thank you").                   
If d = vbYes Then.               
End.             
Exit Sub.                 
End If.               
End Sub.           
Private Sub sum_Click().            
s = 0.              
i = 1.              
Do While i <= 100.            
s = s + i.            
i = i + 1.          
Loop.              
output.Text = s.                  
End Sub.         








2. result 






Private Sub CLEAR_Click().                   
Text1.Text = "".                   
Text2.Text = "".                   
Text3.Text = "".                   
Text4.Text = "".                   
Text5.Text = "".                   
Text6.Text = "".                   
avgvalue.Caption = "".                   
valresult.Caption = "".                   
End Sub.                   
Private Sub EXIT_Click().                  
Dim d As Integer.                   
d = MsgBox("Do you want to exit",vbYesNo + vbQuestion, "Thank You").                   
If d = vbYes Then.                   
End.                   
Else.                   
Exit Sub.                   
End If.                   
End Sub.                   
Private Sub result_Click().                   
Dim t As Boolean.                   
t = True.                   
Dim m1, m2, m3, m4, m5, m6, avg As Variant.                   
m1 = Val(Text1.Text).                   
m2 = Val(Text2.Text).                   
m3 = Val(Text3.Text).                   
m4 = Val(Text4.Text).                   
m5 = Val(Text5.Text).                   
m6 = Val(Text6.Text)
avg = (m1 + m2 + m3 + m4 + m5 + m6) / 6.                   
avgvalue = avg.                   
Select Case t.                   
Case m1 < 40 Or m2 < 40 Or m3 < 40 Or m4 < 40 Or m5 < 40 Or m6 < 40.                   
valresult.Caption = "Fail".                   
Case avg >= 40 And avg < 60 And m1 >= 40 And m2 >= 40 And m3 >= 40 And m4 >= 40 And m5 >= 40 And m6 >= 40
valresult.Caption = "II-Class".                   
Case avg >= 60.                   
valresult.Caption = "I-Class".                   
End Select.                   
End Sub.                   







3. Area and circumference 




Private Sub AREA_Click().                   
Dim a As Double.                   
If shape.Text = "CIRCLE" Then.                   
a = 3.14 * CDbl(RADIUS.Text) * CDbl(RADIUS.Text).                   
MsgBox ("Area of the circle is = " & a).                   
Else.                   
a = CDbl(LENGTH.Text) * CDbl(BREADTH.Text).                   
MsgBox ("Area of the rectangle is = " & a).                   
End If.                   
End Sub.                   
Private Sub EXIT_Click().                   
Dim d As Variant.                   
d = MsgBox("Do you want to exit", vbYesNo + vbQuestion, "Thank You").                   
If d = vbYes Then.                   
End.                   
Exit Sub.                   
End If.                   
End Sub.                   
Private Sub shape_Click().                   
If shape.Text = "CIRCLE" Then.                   
RADIUS.Visible = True.                   
Label2.Visible = True.                   
Label3.Visible = False.                   
Label4.Visible = False.                   
LENGTH.Visible = False.                   
BREADTH.Visible = False.                   
ElseIf shape.Text = "RECTANGLE" Then.                   
RADIUS.Visible = False.                   
Label2.Visible = False.                   
Label3.Visible = True.                   
Label4.Visible = True.                   
LENGTH.Visible = True.                   
BREADTH.Visible = True.                   
End If.                   
End Sub.                   







Graphic editor 





Private Sub backblue_Click(Index As Integer).                   
Shape1.BackColor = vbBlue.                   
End Sub.                   
Private Sub backred_Click(Index As Integer).                   
Shape1.BackColor = vbRed.                   
End Sub.                 
Private Sub backyellow_Click().                   
Shape1.BackColor = vbYellow.                  
End Sub.                   
Private Sub blue_Click(Index As Integer).                   
Shape1.BorderColor = vbBlue.                   
End Sub.                   
Private Sub five_Click().                   
Shape1.BorderWidth = 5.                         
End Sub                   
Private Sub green_Click().                    
Shape1.BorderColor = vbGreen.                   
End Sub.                   
Private Sub red_Click(Index As Integer).                   
Shape1.BorderColor = vbRed.                   
End Sub.                   
Private Sub ten_Click().                   
Shape1.BorderWidth = 10.                   
End Sub.                   
Private Sub two_Click().                          
Shape1.BorderWidth = 2.                   
End sub.                   







Menu editor 





Private Sub close_Click().                   
End.                   
End Sub.                   
Private Sub copy_Click().                   
Clipboard.SetText (tb.SelText).                   
End Sub.                   
Private Sub cut_Click().                  
Clipboard.SetText (tb.SelText).                   
tb.SelText = "".                   
End Sub.                   
Private Sub new_Click().                   
tb.Text = "".                   
End Sub.                   
Private Sub open_Click().                   
CommonDialog1.ShowOpen.                   
tb.LoadFile (CommonDialog1.FileName).                   
End Sub.                   
Private Sub paste_Click().                  
tb.SelText = Clipboard.GetText.                   
End Sub.                 
Private Sub save_Click()                    
CommonDialog1.ShowSave.             
tb.SaveFile (CommonDialog1.FileName)                 
MsgBox ("Your file has been saved").                    
End Sub.                  
       









Swap




#include<iostream.h>                     
void swap(int &i, int &j);                     
void main()                     
{                     
int a,b;                     
cout<<"Enter any two numbers:\n";                     
cin>>a>>b;                     
cout<<"The value of a="<<a<<"\t The value of b="<<b<<endl;                     
swap(a,b);                    
cout<<"\n\n Value after swap\n";                     
cout<<"The value of a="<<a<<"\t The value of b="<<b<<endl;                    
}                     
void swap(int &i, int&j)                     
{                     
int t;                     
t=i;                     
i=j;                     
j=t;                     
}.                   






Reverse the string 




#include<iostream.h>                     
#include<conio.h>                     
#include<string.h>                     
void reverse(char string[]);                     
void main()                     
{                     
char string[80];                     
const int s=80;                     
cout<<"Enter the string:";                     
cin.getline(string,s);                     
cout<<"\n The given string is: "<<string; 
reverse(string);                     
cout<<"\n Reverse string is: "<<string<<endl;                     
getch();                     
}                    
void reverse(char xt[])                     
{                     
int l=strlen(xt);                     
cout<<"\n The length of the string is: "<<l;                     
for(int i=0;i<l/2;i++)                     
{                              
char t=xt[i];                      
xt[i]=xt[l-1-i];                      
xt[l-1-i]=t;                                         
}                     
}                   











Ascending order 






#include<iostream.h>                     
#include<conio.h>                     
void main()                   
{                     
int num[10];                     
int temp, i, j;                     
cout<<"\n Enter any 10 nos:";                     
for(i=0;i<10;i++)                     
cin>>num[i];                     
cout<<"\n\n The given list of numbers is: \n";                     
for(i=0;i<10;i++)                     
cout<<num[i]<<"\t";                     
for(i=0;i<10;i++)                     
for(j=0;j<10;j++)                     
if(num[j]>num[j+1])                     
{                     
temp=num[j];                     
num[j]=num[j+1];                     
num[j+1]=temp;                     
}                     
cout<<"\n\n The sorted list in the ascending order is: \n\n";                     
for(i=0;i<10;i++)                     
cout<<num[i]<<"\t";                     
getch();                     
}.                   








Descending order 






#include<iostream.h>.                   
#include<conio.h>.                   
void main().                   
{.                   
int num[10];                    
int temp,i,j;                    
cout<<"\n Enter any 10 nos : ";                  
for(i=0;i<10;i++).                    
cin>>num[i];                   
cout<<"\n\n The given list of numbers is :\n";                    
for(i=0;i<10;i++).                   
cout<<num[i]<<"\t";                  
for(i=0;i<10;i++).                   
for(j=9;j>0;j- -).                   
if(num[j-1]<num[j]).                   
{.                   
temp=num[j];                    
num[j]=num[j-1];                    
num[j-1]=temp;                    
}.                   
cout<<"\n\n The sorted number in descending order is :\n\n";                    
for(i=0;i<10;i++)
cout<<num[i]<<"\t";                    
getch();                    
}.                   














Area and circumference of circle (C++)






#include<iostream.h>                     
#include<conio.h>                     
class circle                     
{                     
protected:                     
double a,c;                     
float x,y,r;                     
public:                     
void access();                     
void area();                     
void circum();                     
void print();                     
circle();                     
};                     
circle::circle()                     
{                     
x=0;                     
y=0;                     
}                     
void circle::access()                            
{                       
cout<<"\n Enter the value of (x,y): ";                     
cin>>x>>y;                     
}                     
void circle::area()                   
{                     
cout<<"\n Enter the radius : ";                     
cin>>r;                     
a=3.14*r*r;                     
}                     
void circle::circum()                   
{                     
c=2*3.14*r;                     
}.                   
void circle::print()                     
{                     
cout<<"\n\n(x,y)="<<"("<<x<<","<<y<<")";                    
cout<<"\n\n Radius is : "<<r;                      
cout<<"\n\n Circumference is : "<<c<<endl;                     
cout<<"\n Area of circle is : "<<a<<endl;                    
}                     
void main()                     
{                     
circle c1;                     
c1.access();                    
c1.area(); 
c1.circum();                       
c1.print();                          
getch();                     
}.                   
       








Constructor and destructor 




#include<iostream.h>                     
#include<conio.h>                     
class ratio                     
{                     
public:                     
ratio();                     
~ratio();                     
void display();                     
};                     
ratio::ratio()                                    
{                          
cout<<"\n\n OBJECT IS BORN";                    
}                     
void ratio::display()                     
{                     
cout<<"\n\n NOW X IS ALIVE";                     
}                     
ratio::~ratio()                     
{                     
cout<<"\n\n OBJECT DIES"<<endl;                     
}                    
void main()                     
{                     
ratio r;                     
r.display();                     
getch();                     
}                   










Country and capital 









#include<iostream.h>.                   
#include<conio.h>.                   
#include<fstream.h>.                   
#include<iomanip.h>.                   
void main().                   
{.                   
char cname[50], cap[50];                    
ofstream outf1, outf2;                    
outf1.open("country.dat");                    
outf1<<"India"<<endl;                    
outf1<<"Germany"<<endl;                    
outf1<<"China"<<endl;                    
outf1<<"Japan"<<endl;                    
outf1<<"Italy"<<endl;                    
outf1<<"France"<<endl;                    
outf1.close();                   
outf2.open("capital.dat");                    
outf2<<"Delhi"<<endl;                    
outf2<<"Berlin"<<endl;                    
outf2<<"Beijing"<<endl;                    
outf2<<"Tokyo"<<endl;                    
outf2<<"Rome"<<endl;                    
outf2<<"Paris";                    
outf2.close();                    
ifstream inf1, inf2;                    
inf1.open("country.dat");                    
inf2.open("capital.dat");            
while(!inf1.eof() && !inf2.eof()).                   
{.                   
inf1.getline( cname, 50, '\n' );                    
inf2.getline( cap, 50, '\n' );                    
cout<<"\n The capital of "<<cname<<" is "<<cap<<endl;                    
}.                   
inf1.close();                    
inf2.close();                    






position of number 









#include<iostream.h>.                   
int bsearch(int a[10],int dt,int n);                    
void main().                   
{.                   
const n=10;                    
int a[n],i,loc,dt;                    
cout<<"\n Enter 10 numbers in Ascending order: \n";                   
for(i=0;i<n;i++).                   
cin>>a[i];                    
cout<<"\n Enter the number to be searched: \n";                    
cin>>dt;                    
loc=bsearch(a,dt,n);                    
if(loc).                   
cout<<"\n The location of the given number is: "<<loc<<endl;                    
else                     
cout<<"\n The number is not found."<<endl;                    
}.                   
int bsearch(int a[],int dt,int n).                  
{                     
int lb=0,ub=n-1,mid,i;                         
for(i=0;i<n;i++).              
{.                   
mid=(lb+ub)/2;                    
if(a[mid]==dt).                   
return(mid+1);                    
else if(a[mid]<dt).                   
lb=mid+1;                    
else                     
ub=mid-1;                    
}.                   
return 0;                    
}.                   







Class














#include<iostream.h>.                   
#include<conio.h>.                   
class student.                   
{.                   
public:                    
int r;                    
void getrollno().                   
{.                   
cout<<"\n Enter the roll no of student:";                    
cin>>r;                   
}.                   
};                    
class test:public student.                   
{.                   
public:                   
float m1,m2;                    
void getmarks().                                  
{.                        
cout<<"Enter the marks in two subjects:";                    
cin>>m1>>m2;                    
}.                    
};                    
class sports.                  
{.                   
public:                    
float sm;                    
void smarks().                   
{.                   
cout<<"Enter the marks in sports:";                    
cin>>sm;                    
}.                   
};                    
class result:public test,public sports.                   
{.                   
float tm,am;                    
public:                    
void getresult().                   
{.                   
tm=m1+m2+sm;                    
am=tm/3;                    
}.                  
void display().                   
{.                   
cout<<" "<<endl<<endl;                    
cout<<"\n \n*** STUDENT RESULT ***";                    
cout<<"\n \n Student roll number:"<<r<<endl<<endl;                    
cout<<"Marks in two subjects are:"<<m1<<" & "<<m2<<endl<<endl;                    
cout<<"Marks in sports: "<<sm<<endl<<endl;                   
cout<<"Result: Total marks: "<<tm<<endl<<endl;                    
cout<<"\t Average marks: "<<am<<endl<<endl;                    
}.                   
};                    
void main().                   
{.                  
result r;                    
r.getrollno();                    
r.getmarks();                    
r.smarks();                    
r.getresult();                    
r.display();                    
getch();                    
}.                   
          





