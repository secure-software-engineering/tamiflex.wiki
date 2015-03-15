#those statistic is about reflection call used in SweetHome 3D

# Introduction #
This table summarize the reflections calls used in SweetHome 3D. For each type you find the classes where reflection is used.


# Details #

| **Reflection type** | **frequency** |
|:--------------------|:--------------|
| _**Class.forName**_|
|Dynamic implementation of the graphic interface: [GTKStyleClass](GTKStyleClass), [ToolkitClass](ToolkitClass), [GraphicsEnvironmentClass](GraphicsEnvironmentClass), [GlyphViewClass](GlyphViewClass)| 4|
| Overcome the privilege: [SecuritySupportClass](SecuritySupportClass), [UIDefaultsClass](UIDefaultsClass), [CurrencyClass](CurrencyClass), [OutputPropertiesFactoryClass](OutputPropertiesFactoryClass)|5 |
|Avoiding problems of default system class loader: [DataFlavorClass](DataFlavorClass), [ProviderClass](ProviderClass), [SecurityClass](SecurityClass), [PreferencesClass](PreferencesClass), [SwingUtilitiesClass](SwingUtilitiesClass), [HTMLEditorKitClass](HTMLEditorKitClass). |7 |
|Dynamic implementation: [InetAddressClass](InetAddressClass). |1 |
| _**Class.newInstance**_ |
| Dynamic implementation of the graphic interface: [ToolkitClass](ToolkitClass), [GraphicsEnvironmentClass](GraphicsEnvironmentClass), [GlyphViewClass](GlyphViewClass)|3 |
| Dynamic implementation: [InetAddressClass](InetAddressClass). | 1|
| Avoiding problems of default system class loader: [PreferencesClass](PreferencesClass)[HTMLEditorKitClass](HTMLEditorKitClass).| 2|
| _**Constructor.newInstance**_ |
| Secure dynamic input: [AWTKeyStrokeClass](AWTKeyStrokeClass). |2 |
| Dynamic implementation of the graphic interface: [ToolkitClass](ToolkitClass), [GraphicsEnvironmentClass](GraphicsEnvironmentClass), [GlyphViewClass](GlyphViewClass) | 3|
| Dynamic implementation: [InetAddressClass](InetAddressClass). |1 |
| Avoiding problems of default system class loader:[HTMLEditorKitClass](HTMLEditorKitClass),  [PreferencesClass](PreferencesClass)| 2|
| Overcome the privilege: [UIDefaultsClass](UIDefaultsClass)|1 |
| _**Methode.invoke**_ |
| Avoiding system  problems: [GTKPainterClass](GTKPainterClass). | 2|
| Dynamic implementation of the graphic interface: [GTKStyleClass](GTKStyleClass), [LazyActionMapClass](LazyActionMapClass).| 2|
| _**Total**_ |
|Dynamic implementation of the graphic interface: [GTKStyleClass](GTKStyleClass), [ToolkitClass](ToolkitClass), [GraphicsEnvironmentClass](GraphicsEnvironmentClass), [GlyphViewClass](GlyphViewClass), [LazyActionMapClass](LazyActionMapClass).|5 |
| Overcome the privilege: [SecuritySupportClass](SecuritySupportClass), [UIDefaultsClass](UIDefaultsClass), [CurrencyClass](CurrencyClass), [OutputPropertiesFactoryClass](OutputPropertiesFactoryClass)|5 |
| Avoiding problems of default system class loader: [DataFlavorClass](DataFlavorClass), [ProviderClass](ProviderClass), [SecurityClass](SecurityClass), [PreferencesClass](PreferencesClass), [SwingUtilitiesClass](SwingUtilitiesClass), [HTMLEditorKitClass](HTMLEditorKitClass).| 7|
| Dynamic implementation: [InetAddressClass](InetAddressClass).  |1 |
| Secure dynamic input: [AWTKeyStrokeClass](AWTKeyStrokeClass). |2 |
| Avoiding system  problems: [GTKPainterClass](GTKPainterClass). | 2|