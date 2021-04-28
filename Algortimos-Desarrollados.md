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
Este metodo del MainWindow se encarga de enviar las listas creadas en IndentifyStart al servidor para que este pueda modificar la memoria acordemente. Además de esto, este algoritmo se encarga analizar el numero de scopes guardado en las listas para poder llevar a cabo los ciclos while y las condiciones if/else. Estos se encargan de enviar las condiciones en estos procesos al servidor, y añadir o quitar lineas a la lista mainList (encargada de guardar cada una de las instrucciones del codigo) dependiendo de la respuesta recibida. 

***
```C++
if(containsWhile!="Null"){
            string booleanWhile = ifAndElse(containsWhile, true);
            if(booleanWhile =="true"){
                whileNum = whileNum +1;
                std::cout << "Num +1 " << std::endl;
            }else{
                QStringList currentPackage = this->getMainList().front();
                QString currentEndScope = currentPackage.at(5);
                QString currentScope = currentPackage.at(3);

                while(currentEndScope != "true" && currentScope != package.at(3)){
                    std::list<QStringList> tempList = this->getMainList();
                    tempList.pop_front();
                    this->setMainList(tempList);
                    currentPackage = this->getMainList().front();
                    currentScope = currentPackage.at(5);
                    currentScope = currentPackage.at(3);
                } return;
            }
        } if(whileNum > -1){
            std::vector<std::vector<QStringList>> whileVector = this->getWhileVector();
            int whileVectorSize = whileVector.size();
            if(whileVectorSize-1 < whileNum){

                std::vector<QStringList> element;
                whileVector.push_back(element);
            }
            whileVectorSize = whileVector.size();
            for(int i = 0; i < whileVectorSize; i++){
                whileVector[i].push_back(package);

            } this->setWhileVector(whileVector);
            if(package.at(5) == "true"){

                std::list<QStringList> newMainList = this->getMainList();;
                std::vector<QStringList> element = this->getWhileVector()[whileNum];

                int elementSize = element.size();
                for(int i = 0;i < elementSize; i++){
                    newMainList.push_back(element[i]);
                } this->setMainList(newMainList);

                std::vector<std::vector<QStringList>> whileVector = this->getWhileVector();
                whileVector[whileNum].clear();
                this->setWhileVector(whileVector);
                whileNum -=1 ;
            }
        }
```
El codigo que se muestra es el que se utiliza para controlar los ciclos while, revisando flags para ver si se inicia el proceso, guardando intrucciones desde que se inica el scope y añadiendo las intrucciones a mainList una vez que se acaba el scope. 
# ReadBuffer
Este es el algoritmo que permite al cliente recibir y procesar la informacion proveniente del servidor. Este lee la informacion del socket y la convierte en un objeto json, el cual permite determinar si lo recibido es un error que se debe mostrar en Log, nuevas variables que se deben añadir al Ram View o incluso el valor de un cout() que se debe imprimir en la terminal. 

***
```C++
 if (buffer[0] == '{'){
        ui->applicationLogTextEdit->append("WARN    parsing message from the server");
        json jsonBuffer = json::parse(buffer);
        std::cout << jsonBuffer<<endl;
        string referenceFlag = jsonBuffer["referenceFlag"];
```
La seccion del codigo mostrada anteriormente es la funcionalidad del algoritmo para obtener la informacion del socket y guardarlo en un objeto json. Una vez hecho esto, se utiliza lo obtenido del json para modificar el RamVieW, como se muestra en en el siguiente ejemplo.
***
```C++
if(referenceFlag == "true1"){
            vector<string> names = jsonBuffer["value"];
            vector<string> addresses = jsonBuffer["adress"];
            vector<string> references = jsonBuffer["referenceCounter"];

            int i;
            for(i=0;i<names.size();i++){
                QString variableName = QString::fromStdString(names[i]);
                QString variableAddresses = QString::fromStdString(addresses[i]);
                QString variableReference = QString::fromStdString(references[i]);
                ui->nameTextEdit->append(variableName);
                ui->memoryTextEdit->append(variableAddresses);
                ui->valueTextEdit->append("NULL");
                ui->referenceTextEdit->append(variableReference);
            }
            alignText();
        }
``` 

# AnalizeBuffer

Este es el principal algoritmo del servidor de memoria y se encarga de analizar el mensaje en formato json que el cliente c! le entregó y realizar la operación que este le indique, así como responder con otro json que le devuelva los valores de interés para que el cliente ejecute su función. Este está compuesto de muchas verificaciones seguidas de distintos flags, condiciones y palabras clave para que se detecte si lo que el cliente desea es declarar y/o asignar una función, asignar un valor a una variable ya declarada, declarar una referencia, un nuevo struct y sus atributos, o si quiere que el servidor se cierre o reinicie.

***
```C++
        }else if (jsonBuffer["type"] == "int"){
            if(nameToOffsetMap.count(jsonBuffer["name"]) > 0){
                string invalidName = jsonBuffer["name"];
                string storageError ="ERROR   " + invalidName + " has already been declared.";
                cout << storageError << endl;
                memset(buffer,0,255);
                strncpy(buffer, storageError.c_str(),255);
                int n = write(newsockfd,buffer,strlen(buffer));
                if (n < 0){
                    error("ERROR writing to socket");
                }
                resetMemory();
                return;
            }
            char* modifiedVoidPointer = (char*)  startAdress + mainOffset;
            int* placementAdress = (int*) modifiedVoidPointer;
            if(declarationFlag == false){
                string variableValue = jsonBuffer["value"];
                try {
                    long double ld;
                    if (variableValue.back() == 'f'){
                        variableValue.pop_back();
                        if ((std::istringstream(variableValue) >> ld >> std::ws).eof()){
                            *placementAdress = stoi(variableValue);
                        }else{
                            throw variableValue;
                        }
                    }else if ((std::istringstream(variableValue) >> ld >> std::ws).eof()){
                        *placementAdress = stoi(variableValue);
                    }else{
                        double valueOfExpression = checkNumericalValueOfExpression(variableValue);
                        int intToStore = valueOfExpression;
                        *placementAdress = intToStore;
                    }
```


# GetVariableValue

# CheckNumericalExpressionOf
