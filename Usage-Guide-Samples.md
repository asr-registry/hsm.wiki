
### CVV 

```java 

	public static HSMConfig  hsmConfig  = new HSMConfig("127.0.0.1", 6046);
	public static HSMService hsmService = new ThalesHSMService();

		hsmService.cvv().calculateCVV(hsmConfig, "6077990020000011", "000", "2005", "150D8C0DF3348295", "B75E6BCE8B0A1D07",  LoggerFactory.getLogger("HSM"));
		hsmService.cvv().calculateCVV(hsmConfig, "6077990020000011", "620", "2005", "150D8C0DF3348295", "B75E6BCE8B0A1D07",  LoggerFactory.getLogger("HSM"));
		hsmService.cvv().calculateCVV(hsmConfig, "6077990020000011", "999", "2005", "150D8C0DF3348295", "B75E6BCE8B0A1D07",  LoggerFactory.getLogger("HSM"));
		
		hsmService.cvv().calculateCVV(hsmConfig, "6071029990433864", "000", "2401", "150D8C0DF3348295", "B75E6BCE8B0A1D07",  LoggerFactory.getLogger("HSM"));
		hsmService.cvv().calculateCVV(hsmConfig, "6071029990433864", "620", "2401", "150D8C0DF3348295", "B75E6BCE8B0A1D07",  LoggerFactory.getLogger("HSM"));
		hsmService.cvv().calculateCVV(hsmConfig, "6071029990433864", "999", "2401", "150D8C0DF3348295", "B75E6BCE8B0A1D07",  LoggerFactory.getLogger("HSM"));


```


### IBM HSM 

```java

	HSMConfig  hsmConfig  = new HSMConfig("127.0.0.1", 6046);
		HSMService hsmService = new ThalesHSMService();
		hsmService.ibm().calculateOffsetUsingPin(hsmConfig, Utils.getPAN12("6077990020000011"), "9211", Utils.getValidationData("6077990020000011"),
				"4385B5DB5AEAF809",  LoggerFactory.getLogger("HSM"));
		hsmService.ibm().validateTerminalPin(hsmConfig, Utils.getPAN12("4135080060005875"), Utils.getValidationData("4135080060005875"), "E57ECBA24533893C",
				PinBlockFormat.ANSIX98_FORMAT0, "1272", "4385B5DB5AEAF809", "U3DD674BF1A8603473A4A3DD8BE829A2F",  LoggerFactory.getLogger("HSM"));
		hsmService.ibm().validateDUKPTPin(hsmConfig, Utils.getPAN12("0003330089020020"), Utils.getValidationData("0003330089020020"), "1B83AA2E66BA0FCD",
				PinBlockFormat.ISOFORMAT0, "5259", "110000F15CAD880004D6", KSNDescriptor.KSNDES609, "4385B5DB5AEAF809", "UB387DC23B416D398F17E431C3CB72B93",
				 LoggerFactory.getLogger("HSM"));
		hsmService.ibm().validateInterchangePin(hsmConfig, Utils.getPAN12("4135080060005875"), Utils.getValidationData("4135080060005875"), "F8ADC16806B9CDFC",
				PinBlockFormat.ISOFORMAT0, "1395", "4385B5DB5AEAF809", "U0163EE5553AFBEDB2971BD3E1CDED378",  LoggerFactory.getLogger("HSM"));
		
		hsmService.ibm().calculateOffsetUsingPinBlock(hsmConfig, Utils.getPAN12("4135080060005875"), Utils.getValidationData("4135080060005875"),
				"F8ADC16806B9CDFC", PinBlockFormat.ISOFORMAT0, PinKeyType.ZPK, "U0163EE5553AFBEDB2971BD3E1CDED378", "4385B5DB5AEAF809",  LoggerFactory.getLogger("HSM"));
		hsmService.ibm().changePinOffset(hsmConfig, Utils.getPAN12("4135080060005875"), Utils.getValidationData("4135080060005875"), "F8ADC16806B9CDFC",
				PinBlockFormat.ISOFORMAT0, "1395", PinKeyType.ZPK, "U0163EE5553AFBEDB2971BD3E1CDED378", "F8ADC16806B9CDFC", "4385B5DB5AEAF809",  LoggerFactory.getLogger("HSM"));
	
	

```


### Key Management 

```java 


	public static HSMConfig  hsmConfig  = new HSMConfig("127.0.0.1", 6046);
	public static HSMService hsmService = new ThalesHSMService();

	public static GenKeyResponse generateKeyTest() {
		return hsmService.key().generateKey(hsmConfig, KeyType.ZPK, KeyScheme.VARIANT.SINGLE_LEN, LoggerFactory.getLogger("HSM"));
	}

	public static GenKeyResponse generateExportKey() {
		return hsmService.key().generateExportKey(hsmConfig, KeyType.ZPK, VARIANT.TRIPPLE_LEN, ANSI.TRIPPLE_LEN, MasterKeyType.ZMK,
				"U7BCEFD84EB855C60CB45F036F2FA63F1",  LoggerFactory.getLogger("HSM"));
	}

	public static GenKeyResponse deriveIPEKTest() {
		return hsmService.key().deriveIPEK(hsmConfig, "110000F15CAD88F", BDKType.BDK1, "UB387DC23B416D398F17E431C3CB72B93",  LoggerFactory.getLogger("HSM"));
	}

	public static GenKeyResponse deriveExportIPEKTest() {
		return hsmService.key().deriveExportIPEK(hsmConfig, "110000F15CAD880", BDKType.BDK1, "UB387DC23B416D398F17E431C3CB72B93", MasterKeyType.ZMK,
				"U7BCEFD84EB855C60CB45F036F2FA63F1",  LoggerFactory.getLogger("HSM"));
	}

	public static GenKeyResponse importKeyTest() {
		return hsmService.key().importKey(hsmConfig, KeyType.ZPK, VARIANT.DOUBLE_LEN, "X116A0DBF3E7521D9E392D698AEB20AC6", "U869393350325267BA5CE86B9283A4291",
				 LoggerFactory.getLogger("HSM"));

	}

	public static GenKeyResponse exportKeyTest() {
		return hsmService.key().exportKey(hsmConfig, KeyType.MK_AC, "U6C58184333A1628A1EF4F0C3B9C41D37", ANSI.DOUBLE_LEN, MasterKeyType.ZMK,
				"U869393350325267BA5CE86B9283A4291",  LoggerFactory.getLogger("HSM"));

	}

```


###  PVV 

```java 


		HSMConfig  hsmConfig  = new HSMConfig("127.0.0.1", 6046);
		HSMService hsmService = new ThalesHSMService();
		System.out.println(hsmService.pvv().calculatePVVUsingPin(hsmConfig, "102002021168", "1234", "U4F12B3A7123D83B504C9F06D899C5D6B", "1",  LoggerFactory.getLogger("HSM")));
		System.out.println(hsmService.pvv().calculatePVVUsingPinblock(hsmConfig, "102000221352", "7905D63257273DD3", PinBlockFormat.ANSIX98_FORMAT0,
				"U4F12B3A7123D83B504C9F06D899C5D6B", "1", PinKeyType.ZPK, "UB27EC3FAB16D5D4D0DFCC5C3246776E3",  LoggerFactory.getLogger("HSM")));
		;
		System.out.println(
				hsmService.pvv().validateDUKPTPin(hsmConfig, "333008902002", "0068", "1B83AA2E66BA0FCD", PinBlockFormat.ISOFORMAT0, "110000F15CAD880004D6",
						KSNDescriptor.KSNDES609, "U4F12B3A7123D83B504C9F06D899C5D6B", "1", "UB387DC23B416D398F17E431C3CB72B93",  LoggerFactory.getLogger("HSM")));
		System.out.println(hsmService.pvv().validateInterchangePin(hsmConfig, "102000221352", "9858", "7905D63257273DD3", PinBlockFormat.ANSIX98_FORMAT0,
				"U4F12B3A7123D83B504C9F06D899C5D6B", "1", "UB27EC3FAB16D5D4D0DFCC5C3246776E3",  LoggerFactory.getLogger("HSM")));
		;
		System.out.println(hsmService.pvv().validateTerminalPin(hsmConfig, "102000200004", "1685", "60BC4EC98BF9921A", PinBlockFormat.ISOFORMAT1,
				"U4F12B3A7123D83B504C9F06D899C5D6B", "1", "UB9322774320AB911EC740326592F688C",  LoggerFactory.getLogger("HSM")));
		;
		System.out.println(hsmService.pvv().changePVV(hsmConfig, "102000221352", "9858", "7905D63257273DD3", "7905D63257273DD3",
				"U4F12B3A7123D83B504C9F06D899C5D6B", PinBlockFormat.ANSIX98_FORMAT0, "1", PinKeyType.ZPK, "UB27EC3FAB16D5D4D0DFCC5C3246776E3",  LoggerFactory.getLogger("HSM")));

```


### Translation 

```java 


		HSMConfig  hsmConfig  = new HSMConfig("10.100.5.21", 6046);
		HSMService hsmService = new ThalesHSMService();
		hsmService.translator().fromZPKToZPK(hsmConfig, "368320008173", "B58ADECA2C972098", PinBlockFormat.ISOFORMAT0, "UB27EC3FAB16D5D4D0DFCC5C3246776E3",
				PinBlockFormat.ISOFORMAT0, "U401770057601955CD7797A450474C4E1",  LoggerFactory.getLogger("HSM"));

```