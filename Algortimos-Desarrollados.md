# IdentifyStart
Para el procesamiento del texto proporcionado por el editor, se utilizó este algoritmo que crea listas con toda la información necesaria para que el servidor pueda entender lo que fue escrito. El proceso consiste en la separacion del codigo por el caracter ";", de tal manera que se pudieran recibir las intrucciones una por una. Una vez separadas las instrucciones, se preparan las listas buscando expresiones clave como "=", "{" y "}" para despues definir varibles y acciones. Para esto se usaron objetos QString, dados por QT (la libreria utilizada para la creacion de la interfaz grafica).

***
```C++
//Scope  definition
    if(text.contains("{")){
        this->setScopeNum(this->getScopeNum()+1);
        text.remove("{");
    } else if(text.contains("}")){
        this->setScopeNum(this->getScopeNum()-1);
        text.remove("}");
        endScope = "true";
    } scope = QString::fromStdString(std::to_string(this->getScopeNum()));

    //Division by =
    if(text.contains("cout")){
        QString temp = text;
        temp.remove(temp.lastIndexOf(")"),temp.lastIndexOf(")"));
        temp.remove("cout(");
        value = temp;
        if(value.contains("getaddr")){
            value = value.remove("getaddr(").remove(")");
            getAdressFlag = "true";
        }
        nameType = text;
```

***
En este codigo se puede visulizar como a traves de las expresiones mencionadas, se pudo dividir el codigo y procesarlo para obtener la informacion de procesos como los scopes e instanciciones. Una vez hecho esto, de las divisiones se obtiene los tipos, nombres y valores de las variables creadas en el codigo, como se puede ver acontinuacion. 

***
```C++
  if(nameType.contains("int",Qt::CaseSensitive)){
        type = "int";
        name = nameType.remove("int",Qt::CaseSensitive).remove(" ").remove("\n");
    } else if(nameType.contains("double",Qt::CaseSensitive)){
        type = "double";
        name = nameType.remove("double",Qt::CaseSensitive).remove(" ").remove("\n");
    } else if(nameType.contains("long",Qt::CaseSensitive)){
        type = "long";
        name = nameType.remove("long",Qt::CaseSensitive).remove(" ").remove("\n");
    } else if(nameType.contains("char",Qt::CaseSensitive)){
        type = "char";
        name = nameType.remove("char",Qt::CaseSensitive).remove(" ").remove("\n");
    } else if(nameType.contains("float",Qt::CaseSensitive)){
        type = "float";
        name = nameType.remove("float",Qt::CaseSensitive).remove(" ").remove("\n");
    }else if(nameType.contains("cout",Qt::CaseSensitive)){
        type = "cout";
        name = "NULL";
    }else {
        type = "NULL";
        name = nameType.remove(" ").remove("\n");

    }
```
Por ultimo, esta funcion tambien esta encargada de detectar las apariciones de ciclos while y condiciones if/else. 

```C++
if (text.contains("if")){
        text.remove("if(");
        QStringList ifSplit = text.split("{");
        contains = ifSplit.at(0);
        contains.remove(")");
        text = text.mid(text.indexOf("{"));

    }
if (text.contains("while")){
        text.remove("while(");
        QStringList ifSplit = text.split("{");
        whileContains = ifSplit.at(0);
        whileContains.remove(")");
        text = text.mid(text.indexOf("{"));
    }
```
***
# Next

# ReadBuffer

# AnalizeBuffer

# GetVariableValue

# CheckNumericalExpressionOf