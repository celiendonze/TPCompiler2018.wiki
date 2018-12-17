## Programme

```python
''' program : function '''
// V1 sans paramètre ''' function : FUNC_IDENTIFIER '('')' '{' body '}'  ''' 
// V2 avec paramètre ''' function : FUNC_IDENTIFIER parameters_expression '{' body '}'
```



## Booleans
```python
// p_expression_boolean
expression : BOOLEAN
p[0] = AST.BooleanNode(p[1])
```

## Opérateurs condition
condition :

```python
''' expression : expression x expression '''
```

## Actuel

```python
def p_programme_statement(p):
    ''' programme : statement '''
    p[0] = AST.ProgramNode(p[1])

def p_programme_recursive(p):
    ''' programme : statement ';' programme 
    | statement ';' '''
    try:
        p[0] = AST.ProgramNode([p[1]]+p[3].children)
    except:
        p[0] = AST.ProgramNode([p[1]])
        
def p_statement(p):
    ''' statement : assignation
        | structure '''
    p[0] = p[1]

def p_statement_print(p):
    ''' statement : PRINT expression '''
    p[0] = AST.PrintNode(p[2])

def p_structure(p):
    ''' structure : WHILE expression '{' programme '}' '''
    p[0] = AST.WhileNode([p[2],p[4]])

def p_expression_add_strings(p):
    '''expression : STRING '+' STRING'''
    string = p[1] + p[3]
    p[0] = AST.StringNode(string)

def p_expression_op(p):
    '''expression : expression ADD_OP expression
    | expression MUL_OP expression'''
    p[0] = AST.OpNode(p[2], [p[1], p[3]])

def p_expression_num_or_var(p):
    '''expression : NUMBER
        | IDENTIFIER '''
    p[0] = AST.TokenNode(p[1])

def p_expression_paren(p):
    '''expression : '(' expression ')' '''
    p[0] = p[2]

def p_expression_string(p):
    ''' expression : STRING '''
    p[0] = AST.StringNode(p[1].replace("\"",""))

def p_minus(p):
    ''' expression : ADD_OP expression %prec UMINUS'''
    p[0] = AST.OpNode(p[1], [p[2]])
    	
def p_assignation(p):
    ''' assignation : IDENTIFIER '=' expression '''
    p[0] = AST.AssignNode([AST.TokenNode(p[1]),p[3]])
```