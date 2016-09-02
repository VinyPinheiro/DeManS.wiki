**Índice**

1. [Nome de Arquivos](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#1-naming-files)
2. [Classes](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#2-classes)
3. [Métodos](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#3-methods)
4. [Atributos/Variáveis](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#4-attributesvariables)
5. [Tamanho de linha](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#5-line-length)
6. [Comentários](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#6-comments)
    * [6.1. Comentários de Métodos](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#61-method-comments)
    * [6.2. Comentários de Linha Simples/Linhas Múltiplas](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#62-single-linemultiple-lines-comments)
    * [6.3. Statement Comments](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#63-statement-comments)
    * [6.4. Comentário Inicial de Arquivo](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#64-file-initial-comment)
7. [Chaves & Indentação](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#7-keys--indent)
    * [7.1. Regras Gerais](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#71-general-rules)
    * [7.2. Linhas em Branco](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#72-blank-lines)
    * [7.3. Espaços em Branco](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#73-blank-spaces)
    * [7.4. Quebra de Linha](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#74-line-breakers)
    * [7.5. Anotações](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#75-annotations)
8. [Teste](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#8-test)
9. [Exceções](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#9-exceptions)
10. [Asserts](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#10-asserts)
11. [Um Breve Exemplo](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#11-a-very-brief-example)

# **1. Nome dos arquivos**

  Todo o conteúdo do arquivo de projeto deve ser nomeado em Inglês. O nome dos arquivos em Java devem ter o mesmo nome da classe. Java estabelece uma ordem que deve ser usado no arquivo:
* [Comentário Inicial de Arquivo] (https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#64-file-initial-comment)
* Pacote
* Importações
* Classe E é métodos.

Exemplo:

```java
/*****************************
 * Class name: HospitalAdapter (.java)
 * 
 * Purpose: Class that create an item list for the user by inflating the items and putting them on the
 *          screen.
 *****************************/

package mds.gpp.saudeemcasa.adapter;

import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ArrayAdapter;
import android.widget.ImageView;
import android.widget.TextView;

import java.util.ArrayList;

import mds.gpp.saudeemcasa.R;
import mds.gpp.saudeemcasa.model.Hospital;

public class HospitalAdapter extends ArrayAdapter<Hospital>   {

    private Context context = null;
    private ArrayList<Hospital> list = null;
    public static final int COUNT = 15;

    public HospitalAdapter(Context context, ArrayList<Hospital> list){
        super(context, 0, list);
        this.context = context;
        this.list = list;
    }

...

}
```

# **2. Classes**
  O nome das classe deve começar com letra maiúscula no singular, e não deve ser abreviado. As seguintes regras devem ser seguidas:

* Classes públicas devem aparecer primeiro na classe. Privado deve ser passado.
* Os nomes compostos devem seguir o UpperCamelCase padrão, onde cada palavra começa com uma letra maiúscula ** **.
* O nome não deve ter quaisquer outros caracteres diferentes das letras do alfabeto latino.

A ordem dos componentes funcionais da classe são:
* Constantes
* Atributos da classe
* Atributos da instância
* Construtores
* Principais métodos
* Métodos auxiliares

Example:

```java
public class Stablishment {
    private String name = "";
    private float rate = 0;
    private String id;
    private float distance = 0;

    public Stablishment(String name, String telephone) {
        this.name = name;
        this.telephone = telephone;
    }

    public String getId() {
        return id;
    }
    public void setId(String id) {
        this.id = id;
    }

...

}
```

# **3. Métodos**

  Todos os métodos terão seus parâmetros iniciais e finais sem um espaço entre a abertura e o fechamento de parênteses. Cada parâmetro adicional terá uma vírgula no final da sequência e um '' (espaço) para o início do novo parâmetro.

* Métodos deve ser nomeado em lowerCammelCase.
* Métodos precisam de um verbo para descrever a ação que ele executa.

Exampl0:

```java
public void onStatusChanged(String provider, int status, Bundle extras) {
    ...
}

```
  Mensagens de erro devem começar com maiúscula e terminar com um ponto final. Siga o padrão:
```java
msgNeutralBuilder.setTitle("Falha na Conexão").setMessage("Não foi possível baixar os dados do servidor.");        
```

Parâmetros que não são modificados durante a execução do método devem ser declarados constantes e definido "final" seguindo as regras de declaração constante: NAME_NAME

Exemplo:
```java
    public String updateRate(final int RATE, String ANDROID_ID, String HOSPITAL_ID){
        ...
}
```
# **4. Atributos/Variáveis**

Os atributos devem seguir esse padrão de formatação:

* Apenas uma declaração em cada linha.
* Os nomes devem seguir o padrão lowerCamelCase.
* Eles não podem ser abreviados.
* Eles não podem conter caracteres especiais.
* Para os nomes constantes com dois nomes, eles precisam ser separados com o sublinhado e ser escrito todo em letras maiúsculas.
* O uso variáveis globais não é recomendável, mas se utilizada, deve seguir o padrão java: NAME_NAME
* Contantes também deve seguir o padrão: NAME_NAME

Examplo de variáveis:
```java
public class Stablishment {
    
    // Correct way.
    private String postalCode = "";

    // Wrong Way
    private String postalcode = "";

    // Wrong Way
    private String PostalCode = "";

    // Wrong Way
    private String POSTALcode = "";
}
```

Exemplos de variáveis globais:
```java
public class HospitalAdapter extends ArrayAdapter<Hospital> {
    ...
    // Correct way.
    public static final int HOSPITAL_QUANTITY = 15;
    // Wrong way
    public static final int hospital_Quantity = 15;
    // Wrong way
    public static final int hOsPiTal_QuAnTiTy = 15;
    ...
}
```


# **5. Tamanho da Linha**

Evite linhas de mais de 80 caracteres. Quando uma instrução não vai preencher uma única linha, pode ser necessário para quebrá-lo.

# **6. Comentários**
Os comentários devem ser utilizados apenas quando se fala de contexto. O código deve ser auto-explicativo. Exceto no início de classes e métodos públicos, em que deve ser utilizado comentários para documentação Javadoc.

Os comentários devem ser inicializados com letra maiúscula. Na sua extremidade, deve ser adicionar um '.' (Ponto) para indicar a sua extremidade.
### **6.1 Comentário de Métodos**
Para documentar um método público, você deve usar o tipo de '/ ** e * /, e para começar a digitar deve haver um espaço. Os comentários também devem incluir as etiquetas: @param  para os parâmetros, @returns para o valor de retorno e @throws para explicar a exceção de que o método lança.

Exemplo de Comentário de Método:
```java
   /**
     * Save or update rate from user on server database.
     *
     * @param RATE
     *           float value received from user input.
     * @param ANDROID_ID
     *           string value that represents the unique android id.
     * @param HOSPITAL_ID
     *           int value that represents the stablishment unique id.
     *
     * @return 
     *           response from http connection.
     *
     * @throws ConnectionErrorException
     *           there maybe a problem connecting to server.
     */
    public String updateRate(final int RATE, String ANDROID_ID, String HOSPITAL_ID)
            throws ConnectionErrorException {
        assert (RATE >= 0) : "minimum rate value interval.";
        assert (RATE <= 5) : "maximum rate value interval.";
        assert (ANDROID_ID != null) : "Null androidId treatment.";
        assert (ANDROID_ID.length() > 2) : "Minor character androidId treatment.";
        assert (HOSPITAL_ID != null) : "Nothing stored on hospitalId.";
        assert (HOSPITAL_ID.length() >= 1) : "Verify hospitalId minor character.";

        // Define ip address string.
        HttpConnection connection = new HttpConnection();
        final String SERVER_IP_ADDRESS = "http://159.203.95.153:3000/rate/gid/";
        final String IP_ADDRESS_WITH_ANDROID_ID = SERVER_IP_ADDRESS + HOSPITAL_ID + "/aid/"
                + ANDROID_ID;
        final String IP_ADDRESS_WITH_RATING = IP_ADDRESS_WITH_ANDROID_ID + "/rating/" + RATE;

        // Make request.
        final String RESPONSE_WITH_RATES = connection.newRequest(IP_ADDRESS_WITH_RATING);

        return RESPONSE_WITH_RATES;
    }
```

### **6.2 Comentários Linha Simples/Linhas Múltiplas**
Para comentários de linha única, usamos `` //. O `` // pode ser usada dentro de métodos, aulas de dentro, e para breve comentário declaração.

Exemplo de comentário de uma linha:
```java
    public void requestRating() throws ConnectionErrorException {
        // Correct way.
        HttpConnection httpConnection = new HttpConnection(); // New Connection.
    }
```
```java
    public void requestRating() throws ConnectionErrorException {
        /* WRONG WAY TO COMMENT */ 
        HttpConnection httpConnection = new HttpConnection(); /* New Connection */.
    }
```

_The `/*...*/` single line comment is used only in `if-else` statements to show which one don't have an action._

Se os comentários técnicos ultrapassarem uma linha, deve ser alterada de '//' para / * & * /, pulando uma linha para iniciar e uma linha para terminar.

Exemplo de comentário com várias linhas:
```java
        /* 
         * Return the unique instance of DrugstoreController active in the project, in order to
         * not have multiple at the same time.
         */
        return instance;
    }
```

### **6.3 Declaração de Comentários**
Quando a declaração `if`/else` tem nenhuma ação, deixe um comentário como este:

Example 1:
```java
if(DrugStoreDao.instance != null) {
    /*Nothing To Do.*/
} else {
    DrugStoreDao.instance = new DrugStoreDao( context );
}
```
Example 2:
```java
if (drugstoreController.getAllDrugstores().size()>0 && 
                        hospitalController.getAllHospitals().size()>0) {
    toListScreen();
} else {
    /*Nothing To Do.*/
}
```

### **6.4 Comentário Inicial de Arquivo**
Todos os arquivos de origem deve começar com um comentário c-estilo que contém o nome do arquivo, extensão de arquivo, e uma breve descrição da finalidade do programa com duas frases max. A sintaxe comentário deve implorando com trinta * e terminam com * seguindo o exemple:

```java
/*****************************
 * Class name: Hospital (.java)
 *
 * Purpose: Represents a generic hospital entity. Stores the data
 * that characterize the hospital organization.
 ****************************/
```


# **7. Keys & Indent:**

### **7.1 General Rules**

All keys must be in the same line of command. The value of a tab must be equivalent to 4 spaces. Every `if` statement shall have your `else` . If the latter does not take any action should be a comment, as specified in [statement comments](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#63-statement-comments). 

```java
   // Correct way.
    if(gps.canGetLocation()) {
        double userLongitude = gps.getLongitude();
        double userLatitude = gps.getLatitude();

        for(int i = 0; i < list.size(); i++) {
            ...
         }
         sort(list, new DistanceComparator());
         return true;
    } else {
         return false;
    }

   // Wrong Way.
if ( gps.canGetLocation() == true) 
  {
        double userLongitude = gps.getLongitude();
        double userLatitude = gps.getLatitude();

        for ( int i = 0; i < list.size(); i++ ) {
            ...
         }
         sort(list, new DistanceComparator());
         return true;
  }
```

### **7.2 Blank Lines**

The variable declarations and methods must be separated each by a blank line. Between the sentences package & import, must have a blank line. Between imports from different API's there must be a blank line.

```java
package mds.gpp.saudeemcasa.view;

import android.os.Bundle;
import android.support.v4.app.FragmentActivity;

import com.google.android.gms.maps.CameraUpdateFactory;
import com.google.android.gms.maps.GoogleMap;
import com.google.android.gms.maps.SupportMapFragment;

import mds.gpp.saudeemcasa.R;
import mds.gpp.saudeemcasa.controller.DrugStoreController;

public class GoogleMapDrugStore extends FragmentActivity {

    private GoogleMap mMap;
    DrugStoreController controller = DrugStoreController.getInstance(this);

    @Override
    protected void onCreate(Bundle savedInstanceState) 
```

### **7.3 Blank Spaces**

Each attribution, with the operator '=' must be followed with an unitary space before & after. In the use of a comma, there must be an empty space after. There must be space between the closing of parenthesis and method keys. In logical & arithmetic operations, there must be a blank space between the operators and operands.

```java
// Correct Way.
private static final long MIN_TIME_BW_UPDATES = 1000 * 60 * 1;

public Location getLocation() {
    locationManager.requestLocationUpdates(LocationManager.NETWORK_PROVIDER,
                            MIN_TIME_BW_UPDATES, MIN_DISTANCE_CHANGE_FOR_UPDATES, this);
    ...
}

// Wrong Way.
private static final long MIN_TIME_BW_UPDATES=1000*60*1;

public Location getLocation(){
    locationManager.requestLocationUpdates(LocationManager.NETWORK_PROVIDER,
                            MIN_TIME_BW_UPDATES,MIN_DISTANCE_CHANGE_FOR_UPDATES,this);
    ...
}
```

### **7.4 Line Breakers**

Instructions that break the line must be aligned with the operator '+' in the next line. In parameters, the line breaker (if necessary) must be after a comma.

```java
    // Correct Way.
    String jsonPrivate = httpConnectionPrivate.RequestAllDrugstoresByUF("http://159." +
        "203.95.153:3000/farmacia_popular_conveniada");

    // Wrong Way.
    textViewDistance.setText(convertToKM(this.lista.get(position).getDistance()).toString() + " Km");

```

### **7.5 Annotations**

Annotations should be written in previous line, see samples:

```java
    // Correct way.
    @Override
    public int getCount() {
        ...
    }

    // Wrong way.
    @Override public int getCount() {
        ...
    }
```
It should be used in any kind of annotation and any place.

# **8. Test**
The name of the test classes must have "Test" followed by the name of the tested class. 
```java
   TestHospitalDao.java
```
The name of the methods must sugest the funcionality witch is being tested.

```java
 @Test
    public void testGetPostalCode() {
        DrugStore drugStore = new DrugStore();
        drugStore.setPostalCode("2034");
        assertEquals("2034", drugStore.getPostalCode());
    }
```

# **9. Exceptions**

When using resources for exception handling for the methods or logic & arithmetic expressions, these rules apply.

When you finish the 'try', must start in the same line with the 'catch' with a space of the end of one and the beginning of the other.

```java
                try {
                    hospitalController.initControllerHospital();
                } catch (ConnectionErrorException failedConnection) {
                    showMessageOnThread(messageFailedConnection, messageHandler);
                }
```

When using "Throws" to pass the exception on to the next function in order to treat it, the method should look like this: 

```java
    public void initControllerHospital() throws ConnectionErrorException {
```

# **10. Asserts**

When creating assert one must verify parameters to avoid GIGO (garbage in, garbage out). Follow the patterns of the example:

```java
    // Wrong
    public boolean insertDrugstore(DrugStore drugStore) {
        assert(drugStore != null);
        ...
    }
    // Right
    public boolean insertDrugstore(DrugStore drugStore) {
        assert (drugStore != null) : "drugStore object must never be null";
        ...
    }
```


# **11. A Very Brief Example**

```java
/***********************************
 * Class name: ResumedCodeConvention (.java)
 *
 * Purpose: Resume all Code Conventions.
 ***********************************/

// Package of file.
package mds.gpp.saudeemcasa.sample;

// Android API imports.
import android.content.*;
import android.view.*;
import android.widget.*;

// Java API import.
import java.util.ArrayList;

// Project imports.
import mds.gpp.saudeemcasa.R;

/**
 * This is a class comment.
 * Describes something about class.
 */
public class ResumedCodeConvention {
    
    // Hello! This is a single line comment!
    // Always initialize variables, lowerCammelCase, and pay attention on blank spaces.
    private String phraseExample = "";
    
    // This is an global variable. Name like this -> VARIABLE_NAME.
    public static final int MAX_VALUE = 10;

    public ResumedCodeConvention() {
        ...
    }
    
    /*
     * Methods must be named in lowerCammelCase,
     * And needs a verb to describe the action he execute.
     *
     * Oh! By the way, this represents an MULTIPLE LINE COMMENT. 
     */
     public void getPhraseExample() {
         return phraseExample;
     }

     ...

     if(somethingHappened()) {
         // Example of unique usage of /* ... */ single line comment.
         /* ! Nothing To Do. */
     } else if() {
         ...
     } else {
         ...
     }
     
     
}
```
