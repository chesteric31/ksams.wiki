KSAMS Entity Relationship Diagram
---------------------------------

|ARMOR      |
|-----------|
|ID         |
|NAME       |
|FK_CATEGORY|

|ARMOR_CATEGORY|
|--------------|
|ID            |
|NAME          |

|ARMOR_VERSION |
|--------------|
|ID            |
|NAME          |
|IMAGE         |
|FK_ARMOR      |
                  
|ARMOR_STRENGTH|  
|--------------|  
|ID            |  
|VALUE         |
|FK_ARMOR      |
|FK_STRENGTH   |
  
|STRENGTH|  
|--------|  
|ID      |  
|NAME    |
