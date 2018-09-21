# **1. Vector:**    

**Header file:** #include\<vector>     

## **Declaration:**     
**_1-d vector:_** vector\<int> v;      
**_1-d vector of n size:_** vector\<int> v(n);     
**_1-d vector of n size initialized with x:_** vector\<int> v(n,x);          
**_2-d vector:_** vector\<vector\<int> > v;      
**_2-d vector of n size:_** vector\<vector\<int> > v(n,vector\<int>(n));    
**_2-d vector of n size initialized with x:_** vector\<vector\<int> > v(n,vector\<int>(n,x));     

## **Declaring 2D vector globally:**     
**_Global declaration:_** vector\<vector\<int> > v;      
**_Declare within the function:_** v=vector\<vector\<int> >(n,(n,0));       
         
## **Insert:**      
**_Inserting x in vector v:_** v.push_back(x)      
      
## **Get length:**      
**_Length of vector v:_** v.size()      
        
## **Sort:**    
**_header file:_** #include\<algorithm>    
**_Sorting elements of vector v:_** sort(v.begin(),v.end());  

## **Iterator:**       
vector<int>::iterator it;       
for (it = v.begin() ; it != v.end(); ++it)      
    cout << *it<<endl;         
    
# **2. Set**      

**Header file:** #include\<set>      
         
## Insert:      
**_Inserting x in set s:_** s.insert(x)     
              
#  **3. List**       
        
**Header file:** #include\<list>

#  4. Map              
#include\<map>        
     
## Insert:    
map<char,int> m;      
1. m.insert (pair<char,int>('a',100) );
2. m.insert(make_pair('b',200));
3. pair<char,int> p;
   p=make_pair('c',300);
   m.insert(p);      
         
#  4. Stack       
#include\<stack>        
        
stack<int> st; 
     
st.push('x');      
           
char x=st.top();      
st.pop();          
         
if(st.empty())      
 cout<<"empty";      

#  5. Queue       
#include\<queue>        
        
queue<int> q; 
     
q.push('x');      
           
char x=q.front();      
q.pop();          
         
if(q.empty())      
 cout<<"empty";     

**String Operations:**     
* **istringstream Class**       
int main () {              
  istringstream iss;                
  string strvalues = "32 240 2 1450";               
  iss.str (strvalues);           
  for (int n=0; n<4; n++)             
  {            
    int val;              
    iss >> val;            
    cout << val << '\n';             
  }           
  cout << "Finished writing the numbers in: ";              
  cout << iss.str() << '\n';            
  return 0;           
}                 
**Edit & Run**                
32             
240               
2              
1450          
Finished writing the numbers in: 32 240 2 1450      
* **String to integer**      
string str="12";
int x=stoi(str);              
 

 

