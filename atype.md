     <xs:include schemaLocation="http://bsbb.eu/textcontent.xsd"></xs:include>
     <xs:complexType name="atype">
       <xs:sequence>
           <xs:element name="id" type="stringtype"/>
           <xs:element name="title" type="stringtype"/>
           <xs:element name="kapitel" type="textcontent"
                       minOccurs="1"
                       maxOccurs="4"/>
       </xs:sequence>
    </xs:complexType>