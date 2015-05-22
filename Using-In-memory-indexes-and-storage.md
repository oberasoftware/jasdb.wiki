JasDB can run with full in memory based indexes and record storage. The following configuration needs to be used in that case:

```
    <Storage>
        <RecordWriter provider="inmemory"/>
        <!--<RecordWriter provider="transactional"/>-->
    </Storage>
```