![Convenção de Código do Projeto](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/cabecalho_convencaoCodigoProjeto.PNG)

**Índice**

1. [Nome de Arquivos](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#1-nome-dos-arquivos)
2. [Classes](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#2-classes)
3. [Métodos](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#3-métodos)
4. [Atributos/Variáveis](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#4-atributosvariáveis)
5. [Tamanho de linha](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#5-tamanho-da-linha)
6. [Comentários](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#6-coment%C3%A1rios)
    * [6.1. Comentários de Métodos](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#61-coment%C3%A1rio-de-m%C3%A9todos)
    * [6.2. Comentários de Linha Simples/Linhas Múltiplas](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#62-coment%C3%A1rios-linha-simpleslinhas-m%C3%BAltiplas)
    * [6.3. Declaração de Comentários](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#63-declara%C3%A7%C3%A3o-de-coment%C3%A1rios)
    * [6.4. Comentário Inicial de Arquivo](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#64-coment%C3%A1rio-inicial-de-arquivo)
7. [Chaves & Indentação](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#7-chaves--indenta%C3%A7%C3%A3o)
    * [7.1. Regras Gerais](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#71-regras-gerais)
    * [7.2. Linhas em Branco](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#72-linhas-em-branco)
    * [7.3. Espaços em Branco](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#73-espa%C3%A7os-em-branco)
    * [7.4. Quebra de Linha](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#74-quebra-de-linha)
    * [7.5. Anotações/Annotations](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#75-anota%C3%A7%C3%B5esannotations)
8. [Teste](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#8-teste)
9. [Exceções](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#9-exce%C3%A7%C3%B5esexceptions)
10. [Asserts](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#10-assertivasasserts)
11. [Um Breve Exemplo](https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#11-um-breve-exemplo)

# **1. Nome dos arquivos**

  Todo o conteúdo do arquivo de projeto deve ser nomeado em Inglês. O nome dos arquivos em Java devem ter o mesmo nome da classe. Java estabelece uma ordem que deve ser usado no arquivo:
* [Comentário Inicial de Arquivo] (https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#64-coment%C3%A1rio-inicial-de-arquivo)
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


# **7. Chaves & Indentação:**

### **7.1 Regras Gerais**

Todas as chaves devem estar na mesma linha de comando. O valor de um separador deve ser equivalente a 4 espaços. Cada declaração de `if`deve ter o seu respectivo `else`. Se este último não tomar qualquer ação deve haver um comentário, conforme especificado no [Comentários declaração] (https://github.com/VinyPinheiro/DeManS/wiki/Convenção-de-Código-do-Projeto#63-statement-comments ).

```java
   // Maneira Correta/Correct way.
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

   // Maneira Errada/Wrong Way.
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

### **7.2 Linhas em Branco**

As declarações e os métodos de variáveis devem ser separados cada um por uma linha em branco. Entre o pacote de importação e frases, deve ter uma linha em branco. Entre as importações de diferentes APIs deve haver uma linha em branco.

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

### **7.3 Espaços Em Branco**

Cada atribuição, com o operador '=' deve ser seguido com um espaço unitário antes e depois. Na utilização de uma vírgula, tem de haver um espaço vazio depois. Deve haver espaço entre o fechamento de parênteses e chaves de método. Em operações lógicas e aritméticas, deve haver um espaço em branco entre os operadores e operandos.

```java
// Maneira Correta/Correct Way.
private static final long MIN_TIME_BW_UPDATES = 1000 * 60 * 1;

public Location getLocation() {
    locationManager.requestLocationUpdates(LocationManager.NETWORK_PROVIDER,
                            MIN_TIME_BW_UPDATES, MIN_DISTANCE_CHANGE_FOR_UPDATES, this);
    ...
}

// Maneira Errada/Wrong Way.
private static final long MIN_TIME_BW_UPDATES=1000*60*1;

public Location getLocation(){
    locationManager.requestLocationUpdates(LocationManager.NETWORK_PROVIDER,
                            MIN_TIME_BW_UPDATES,MIN_DISTANCE_CHANGE_FOR_UPDATES,this);
    ...
}
```

### **7.4 Quebra de Linha**

Instruções que quebram a linha deve estar alinhado com o operador '+' na linha seguinte. Em parâmetros, o disjuntor de linha (se necessário) deve ser depois de uma vírgula.

```java
    // Mneira Correta/Correct Way.
    String jsonPrivate = httpConnectionPrivate.RequestAllDrugstoresByUF("http://159." +
        "203.95.153:3000/farmacia_popular_conveniada");

    // Maneira Errada/Wrong Way.
    textViewDistance.setText(convertToKM(this.lista.get(position).getDistance()).toString() + " Km");

```

### **7.5 Anotações/Annotations**

Anotações deve ser escrito em linha anterior, ver amostras:

```java
    // Modo Correto/Correct way.
    @Override
    public int getCount() {
        ...
    }

    // Modo Errado/Wrong way.
    @Override public int getCount() {
        ...
    }
```
Esse tipo de regra deve ser aderida a qualquer tipo de anotação presente no código.

# **8. Teste**
O nome das classes de teste devem ser iniciados pela palavra "Test" seguido do nome da classe testada.
```java
   TestHospitalDao.java
```
O nome dos métodos devem sugerir a funcionalidade que está sendo testado.

```java
 @Test
    public void testGetPostalCode() {
        DrugStore drugStore = new DrugStore();
        drugStore.setPostalCode("2034");
        assertEquals("2034", drugStore.getPostalCode());
    }
```

# **9. Exceções/Exceptions**

Ao usar os recursos para manipulação de exceção para os métodos ou expressões lógica e aritmética, essas regras se aplicam.

```java
                try {
                    hospitalController.initControllerHospital();
                } catch (ConnectionErrorException failedConnection) {
                    showMessageOnThread(messageFailedConnection, messageHandler);
                }
```

Ao usar "Throws" para passar a exceção para a próxima função, a fim de tratá-lo, o método deve ser semelhante a este:

```java
    public void initControllerHospital() throws ConnectionErrorException {
```

# **10. Assertivas/Asserts**

Ao criar assertivas deve-se verificar parâmetros para evitar GIGO (Garbage In, Garbage Out). Seguir os padrões de exemplo:

```java
    // Errado/Wrong
    public boolean insertDrugstore(DrugStore drugStore) {
        assert(drugStore != null);
        ...
    }
    // Certo/Right
    public boolean insertDrugstore(DrugStore drugStore) {
        assert (drugStore != null) : "drugStore object must never be null";
        ...
    }
```


# **11. Um Breve Exemplo**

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
