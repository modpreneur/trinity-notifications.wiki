# Trinity Notifikace [cz]
### 
Knihovna pro zachytávání změn v entitách. Změny v entitách se dále odesílají na klienty (weby). 
Aplikace A notifikuje aplikaci B (klient). 

[UML](https://www.lucidchart.com/documents/view/a4e9c391-0238-449c-9210-23510a74d954)

## Základní nastavení:

### Entita:
Libovolná entita u které chceme zachytávat změnu. 

**Source** - Zdroj pro notifikaci - atribut nebo metoda.

**Methods** - http metoda( **put, post, delete** )

    use Trinity\NotificationBundle\Annotations as N; 
    /**
     * User
     * @N\Source(columns="id, username, email, firstName, lastName, avatar, locked")
     * @N\Methods(types={"put", "delete"})
     *
     */
     class User {

    }

### Client
Klient je třída, která je notifikována o změně. Příkladem může být aplikace A, která používá notifikace a chce informovat aplikaci B, že u ní došlo ke změně jména u uživatele. 

        class Client implements IClient{
        /**
        * Get notifyUrl.
        *
        * @return string
        */
        public function getNotifyUrl()
        {
            return $this->url.'/'.self::NOTIFY_URI;
        }
    }

