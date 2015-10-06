#Driver
Je třída, která je rozšířena `BaseDrivrem` a `INotificationDriver`. Samotný driver pak musí nést funkci:
    
    public function execute($entity, $client, $params = []){
       //...
    }

tado metoda se pak stará o vykonání příkazu. 


##ApiDriver 

    Trinity\NotificationBundle\Drivers\ApiDriver\ApiDriver

Jedná se prozatím jediné rozšíření notifikací. Tento driver se stará o přeposílání zpráv mezi dvěma klienty. Klient **A** vyvolá změnu, kterou pomocí notifikace předává klientu **B**. Tato zpráva je rozšířena o **secreat key** klienta **A**.