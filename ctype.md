        <xs:include schemaLocation="http://bsbb.eu/fachtype.xsd"></xs:include>

	<xs:complexType name="ctype">
		<xs:sequence>
			<xs:element name="fach" type="fachtype" minOccurs="2"
				maxOccurs="50" />
		</xs:sequence>
	</xs:complexType>

Der Teil C besteht aus 28 (40) [[Fachteilen|fachtype]]. Die amtliche Fassung hat 28 Fachteile, der Online-Plan hat 41, weil der zum amtlichen Plan "Moderne Fremdsprachen" die 13 in Berlin-Brandenburg angebotenen modernen Sprachen dazukomen. Schließlich benötigen wir fachspezifische IDs für die Metadaten. Moderne Fremdsprachen bleibt im XML trotzdem, weil es auch Material gibt, das für alle FS relevant ist. Im RLP-Online, wird es in allen FS verlinkt.