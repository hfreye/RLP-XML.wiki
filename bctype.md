     <xs:include schemaLocation="http://bsbb.eu/textcontent.xsd"></xs:include>
     <xs:include schemaLocation="http://bsbb.eu/c2type.xsd"></xs:include>


     <xs:complexType name="bctype">
       <xs:sequence>
           <xs:element name="id" type="stringtype"/>
           <xs:element name="title" type="stringtype"/>
           <xs:element name="bc1" type="textcontent"/>
           <xs:element name="bc2" type="textcontent"/>
           <xs:element name="bc3" type="c2type"/>
       </xs:sequence>
     </xs:complexType>

Die Basiscurricula (Sprachbildung und Medienbildung) haben nach einleitenden Abschnitten ([[Fließtexte|textcontent]]) einen Abschnitt mit Kompetenzen und Standards ähnlich zu den [[C2-Teilen|c2type]] in den [[Fächern|fachtype]]. 