##Anotace entit

    use Trinity\NotificationBundle\Annotations as Notification;
    /**
    * Class Entity.
    *
    * ...
    *
    * @Notification\Source(columns="name, email, createdAt")
    * @Notification\Methods(types={"put", "post", "delete"})
    */
    class Entity{
      // ...
    }

****Source - pokud bude u jednoho či více atributů nalezena změna oproti původní hodnotě, bude provedena notifikace.

****Methods - definice HTTP metod, na které se má reagovat. 