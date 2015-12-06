# Code for Calculator in Java using Swing & Awt


import javax.swing.*;

import java.awt.*;

import java.awt.event.ActionEvent;

import java.awt.event.ActionListener;


public class newCalculator extends ActionListener

{

JTextField txt;

JFrame frame;

JButton bn1,bn2,bn3,bn4,bn5,bn6,bn7,bn8,bn9,bn0,

bndiv,bnmul,bneq,bnsub,bnadd,bnclr,bndel,bndec;

private static double x,y,ans;

private static int operator;

newCalculator()

{

frame=new JFrame("newCalculator");

txt=new JTextField();

bn1=new JButton("1");

bn2=new JButton("2");

bn3=new JButton("3");

bn4=new JButton("4");

bn5=new JButton("5");

bn6=new JButton("6");

bn7=new JButton("7");

bn8=new JButton("8");

bn9=new JButton("9");

bn0=new JButton("0");

bndiv=new JButton("/");

bnmul=new JButton("*");

bnadd=new JButton("+");

bnsub=new JButton("-");

bndec=new JButton(".");

bneq=new JButton("=");

bndel=new JButton("Delete");

bnclr=new JButton("Clear");

txt.setBounds(30, 40, 280, 30);

bn7.setBounds(40, 100, 50, 40);

bn8.setBounds(110, 100, 50, 40);

bn9.setBounds(180, 100, 50, 40);

bndiv.setBounds(250, 100, 50, 40);

bn4.setBounds(40, 170, 50, 40);


bn5.setBounds(110, 170, 50, 40);

bn6.setBounds(180, 170, 50, 40);

bnmul.setBounds(250, 170, 50, 40);

bn1.setBounds(40, 240, 50, 40);

bn2.setBounds(110, 240, 50, 40);

bn3.setBounds(180, 240, 50, 40);

bnsub.setBounds(250, 240, 50, 40);

bndec.setBounds(40, 310, 50, 40);

bn0.setBounds(110, 310, 50, 40);

bneq.setBounds(180, 310, 50, 40);

bnadd.setBounds(250, 310, 50, 40);

bndel.setBounds(60, 380, 100, 40);

bnclr.setBounds(180, 380, 100, 40);

frame.add(txt);

frame.add(bn7);

frame.add(bn8);

frame.add(bn9);

frame.add(bndiv);

frame.add(bn4);

frame.add(bn5);

frame.add(bn6);

frame.add(bnmul);

frame.add(bn1);

frame.add(bn2);

frame.add(bn3);

frame.add(bnsub);

frame.add(bndec);

frame.add(bn0);

frame.add(bneq);

frame.add(bnadd);

frame.add(bndel);

frame.add(bnclr);

frame.setLayout(null);

frame.setVisible(true);

frame.setSize(350,500);

frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

frame.setResizable(false);

bn1.addActionListener(this);

bn2.addActionListener(this);

bn3.addActionListener(this);

bn4.addActionListener(this);

bn5.addActionListener(this);

bn6.addActionListener(this);

bn7.addActionListener(this);

bn8.addActionListener(this);

bn9.addActionListener(this);

bn0.addActionListener(this);

bnadd.addActionListener(this);

bndiv.addActionListener(this);

bnmul.addActionListener(this);

bnsub.addActionListener(this);

bndec.addActionListener(this);

bneq.addActionListener(this);

bndel.addActionListener(this);

bnclr.addActionListener(this);

}

public void actionPerformed(ActionEvent e)

{

if(e.getSource()==bn1)

txt.setText(txt.getText().concat("1"));

if(e.getSource()==bn2)

txt.setText(txt.getText().concat("2"));

if(e.getSource()==bn3)

txt.setText(txt.getText().concat("3"));

if(e.getSource()==bn4)

txt.setText(txt.getText().concat("4"));

if(e.getSource()==bn5)

txt.setText(txt.getText().concat("5"));

if(e.getSource()==bn6)

txt.setText(txt.getText().concat("6"));

if(e.getSource()==bn7)

txt.setText(txt.getText().concat("7"));

if(e.getSource()==bn8)

txt.setText(txt.getText().concat("8"));

if(e.getSource()==bn9)

txt.setText(txt.getText().concat("9"));

if(e.getSource()==bn0)

txt.setText(txt.getText().concat("0"));

if(e.getSource()==bndec)

txt.setText(txt.getText().concat("."));

if(e.getSource()==bnadd)

{

x=Double.parseDouble(txt.getText());

operator=1;

txt.setText("");

}

if(e.getSource()==bnsub)

{

x=Double.parseDouble(txt.getText());

operator=2;

txt.setText("");

}

if(e.getSource()==bnmul)

{

x=Double.parseDouble(txt.getText());

operator=3;

txt.setText("");

}

if(e.getSource()==bndiv)

{

x=Double.parseDouble(txt.getText());

operator=4;

txt.setText("");

}

if(e.getSource()==bneq)

{

b=Double.parseDouble(txt.getText());

switch(operator)

{

case 1: 

        ans=x+y;

        break;

case 2: 

        ans=x-y;

        break;

case 3: 

        ans=x*y;

        break;

case 4:   

        ans=x/y;

        break;

default:    

        ans=0;

}

txt.setText(" "+ans);

}

if(e.getSource()==bnclr)

txt.setText(" ");

if(e.getSource()==bndel)

{

String st = txt.getText();

txt.setText(" ");

for(int c=0 ; c<st.length()-1;c++)

txt.setText(txt.getText()+st.charAt(c));

}

}

public static void main(String[] args)

{
 newCalculator();  //Calling a class

}

}