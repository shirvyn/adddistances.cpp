#include<iostream.h>
#include<conio.h>
class distance
{
	private:
		int feet;
		float inches;
	public:
		distance(int ft,float inch):feet(ft),inches(inch)
		{}
		void display()
		{
			cout<<feet<<"` " <<inches<<"``"<<endl;
		}
		complex add(complex x);
};
complex distance:: add (complex x)
{
	distance y;
	y.feet = feet + x.feet;
	y.inches = inches + x.inches;
	if(y.inches >= 12)
	{
		y.inches -= 12;
		y.feet += 1;
	}
	return y;
}
void main()
{
	clrscr();
	distance d1(2,5.5), d2(3,8);
	d1.display();
	d2.display();
	distance d3 = d1.add(d2);
	d3.display;

	getch();
}