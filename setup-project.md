- maven

```
<dependency>
<groupId>org.hibernate</groupId>
<artifactId>hibernate-entitymanager</artifactId>
<version>5.0.0.Final</version>
</dependency>
```

- persistence.xml

```
<persistence
version="2.1"
xmlns="http://xmlns.jcp.org/xml/ns/persistence"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
http://xmlns.jcp.org/xml/ns/persistence_2_1.xsd">
  <persistence-unit name="HelloWorldPU">
    <jta-data-source>myDS</jta-data-source>
      <class>org.jpwh.model.helloworld.Message</class>
      <exclude-unlisted-classes>true</exclude-unlisted-classes>
      <properties>
         <property
           name="javax.persistence.schema-generation.database.action"
           value="drop-and-create"/>
         <property name="hibernate.format_sql" value="true"/>
         <property name="hibernate.use_sql_comments" value="true"/>
      </properties>
   </persistence-unit>
</persistence>
```

- simple class

```
package org.jpwh.model.helloworld;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
@Entity
public class Message {
@Id
@GeneratedValue
private Long id;
private String text;
public String getText() {
return text;
}
public void setText(String text) {
this.text = text;
}
}
```

- query DB

```
EntityManagerFactory emf =
Persistence.createEntityManagerFactory("HelloWorldPU");

UserTransaction tx = TM.getUserTransaction();
tx.begin();
EntityManager em = emf.createEntityManager();
Message message = new Message();
message.setText("Hello World!");
em.persist(message);
tx.commit();
// INSERT into MESSAGE (ID, TEXT) values (1, 'Hello World!')

tx.begin();
List<Message> messages =
em.createQuery("select m from Message m").getResultList();
// SELECT * from MESSAGE
assertEquals(messages.size(), 1);
assertEquals(messages.get(0).getText(), "Hello World!");
messages.get(0).setText("Take me to your leader!");
tx.commit();
// UPDATE MESSAGE set TEXT = 'Take me to your leader!' where ID = 1

em.close();
```