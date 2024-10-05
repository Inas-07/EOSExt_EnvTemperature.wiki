copy and paste the following codes into your TextDataBlock.json. Remember to double check possible duplicated persistentIDs.

IMPORTANT: do not modify `name` of the block!

```
{
    "SkipLocalization": false,
    "English": "SUIT TEMP: <color=orange>{0}%</color>",
    "MaxCharacterLength": 0,
    "Description": "",
    "CharacterMetaData": 2,
    "Mood": 0,
    "Chinese_Traditional": {
        "Translation": "體感溫度: <color=orange>{0}%</color>",
        "ShouldTranslate": false
    },
    "Chinese_Simplified": {
        "Translation": "体感温度: <color=orange>{0}%</color>",
        "ShouldTranslate": false
    },
    "ExportVersion": 1,
    "ImportVersion": 1,
    "name": "EnvTemperature.Text",
    "internalEnabled": true,
    "persistentID": 4294966448 // can take any id
}
```