#those statistic is about reflection call used in SweetHome 3D

# Introduction #
This table summarize the reflections calls used in SweetHome 3D. For each type you find the classes where reflection is used.


# Details #

| **Reflection type** | **frequency** |
|:--------------------|:--------------|
| _**Class.forName**_|
|Dynamic implementation of the graphic interface: [GTKStyleClass](GTKStyleClass.md), [ToolkitClass](ToolkitClass.md), [GraphicsEnvironmentClass](GraphicsEnvironmentClass.md), [GlyphViewClass](GlyphViewClass.md)| 4|
| Overcome the privilege: [SecuritySupportClass](SecuritySupportClass.md), [UIDefaultsClass](UIDefaultsClass.md), [CurrencyClass](CurrencyClass.md), [OutputPropertiesFactoryClass](OutputPropertiesFactoryClass.md)|5 |
|Avoiding problems of default system class loader: [DataFlavorClass](DataFlavorClass.md), [ProviderClass](ProviderClass.md), [SecurityClass](SecurityClass.md), [PreferencesClass](PreferencesClass.md), [SwingUtilitiesClass](SwingUtilitiesClass.md), [HTMLEditorKitClass](HTMLEditorKitClass.md). |7 |
|Dynamic implementation: [InetAddressClass](InetAddressClass.md). |1 |
| _**Class.newInstance**_ |
| Dynamic implementation of the graphic interface: [ToolkitClass](ToolkitClass.md), [GraphicsEnvironmentClass](GraphicsEnvironmentClass.md), [GlyphViewClass](GlyphViewClass.md)|3 |
| Dynamic implementation: [InetAddressClass](InetAddressClass.md). | 1|
| Avoiding problems of default system class loader: [PreferencesClass](PreferencesClass.md)[HTMLEditorKitClass](HTMLEditorKitClass.md).| 2|
| _**Constructor.newInstance**_ |
| Secure dynamic input: [AWTKeyStrokeClass](AWTKeyStrokeClass.md). |2 |
| Dynamic implementation of the graphic interface: [ToolkitClass](ToolkitClass.md), [GraphicsEnvironmentClass](GraphicsEnvironmentClass.md), [GlyphViewClass](GlyphViewClass.md) | 3|
| Dynamic implementation: [InetAddressClass](InetAddressClass.md). |1 |
| Avoiding problems of default system class loader:[HTMLEditorKitClass](HTMLEditorKitClass.md),  [PreferencesClass](PreferencesClass.md)| 2|
| Overcome the privilege: [UIDefaultsClass](UIDefaultsClass.md)|1 |
| _**Methode.invoke**_ |
| Avoiding system  problems: [GTKPainterClass](GTKPainterClass.md). | 2|
| Dynamic implementation of the graphic interface: [GTKStyleClass](GTKStyleClass.md), [LazyActionMapClass](LazyActionMapClass.md).| 2|
| _**Total**_ |
|Dynamic implementation of the graphic interface: [GTKStyleClass](GTKStyleClass.md), [ToolkitClass](ToolkitClass.md), [GraphicsEnvironmentClass](GraphicsEnvironmentClass.md), [GlyphViewClass](GlyphViewClass.md), [LazyActionMapClass](LazyActionMapClass.md).|5 |
| Overcome the privilege: [SecuritySupportClass](SecuritySupportClass.md), [UIDefaultsClass](UIDefaultsClass.md), [CurrencyClass](CurrencyClass.md), [OutputPropertiesFactoryClass](OutputPropertiesFactoryClass.md)|5 |
| Avoiding problems of default system class loader: [DataFlavorClass](DataFlavorClass.md), [ProviderClass](ProviderClass.md), [SecurityClass](SecurityClass.md), [PreferencesClass](PreferencesClass.md), [SwingUtilitiesClass](SwingUtilitiesClass.md), [HTMLEditorKitClass](HTMLEditorKitClass.md).| 7|
| Dynamic implementation: [InetAddressClass](InetAddressClass.md).  |1 |
| Secure dynamic input: [AWTKeyStrokeClass](AWTKeyStrokeClass.md). |2 |
| Avoiding system  problems: [GTKPainterClass](GTKPainterClass.md). | 2|