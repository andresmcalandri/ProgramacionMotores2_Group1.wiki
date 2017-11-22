**Para implementar el sistema**
1. Importe el asset
2. En la escena que quiere implementar el dialogo vayan a la pestaña de DialogueEditor y seleccionen "Create Dialogue Cavnas"
3. Arrastren la camara que quieren que renderize el sistema al "Render camara" en el Cavnas dentro del DialogueCavnas
4. Se pueden crear un nuevo dialogo desde "DialogueEditor/Editor", File y desde ahí new para crear nuevo o Load para cargar y modificar un antiguo
5. En "Name" se poner como quieren que se llame la carpeta que contenga el Dialogo
6. "Create window" crea nodos, dentro de los mismos hay un "Name" y un "Localization Key". El primero corresponde al nombre de la persona que habla y el segundo es la palabra que el Localizador buscara en el texto apropiado para reemplazar.
7. Unir nodos a la derecha conecta los dialogos, si solo es una union el dialogo ira directo de uno al otro. Si hay más de una union las interpreta como opciones a seleccionar. Si son más de 2 se puede scrollear entre las respuestas.
8. Los dialogos se guardan en Resources/Dialogues
9. Para que levanten el texto correspondiente es importante crear archivos de texto que contengan el texto a reemplazar en Resources/LocalizationFiles. Ejemplos de como deben ser estructurados estan incluidos en el Asset
10. La configuración de la localización se hace en DialogueEditor/Localization/Manage
