### Redis の実装サンプル

import
```
"github.com/gomodule/redigo/redis"
```

```
func redisSetString(key string, value string, c redis.Conn) {
	c.Do("SET", key, value)
}

func redisSetInt(key string, value int, c redis.Conn) {
	c.Do("SET", key, value)
}

func redisDel(key string, c redis.Conn) {
	c.Do("DEL", key)
}

func redisGetString(key string, c redis.Conn) (string, error) {
	s, err := redis.String(c.Do("GET", key))
	if err != nil {
		return "", errors.New("nothing key")
	}

	return s, nil
}

const reservationKey = "event-%s-sheet-%s-%s"

func storeReservation(eventId int64, sheetRank string, sheetId int64, value string, c redis.Conn) {
	redisSetString(fmtReservationKey(eventId, sheetRank, sheetId), value, c)
}

func getReservation(eventId int64, sheetRank string, sheetId int64, c redis.Conn) {
	redisGetString(fmtReservationKey(eventId, sheetRank, sheetId), c)
}

func fmtReservationKey(eventId int64, sheetRank string, sheetId int64) string {
	return fmt.Sprintf(reservationKey, strconv.FormatInt(eventId, 10), sheetRank, strconv.FormatInt(sheetId, 10))
}

//実装サンプル
func redisSample() {

	c := redisConnection()
	defer c.Close()

	key := "my-key"

	redisSetString(key, "hogehoge", c)
	value, err := redisGetString(key, c)

	if err != nil {
		log.Fatalf("1回目 %s", err.Error())
	}

	log.Println(value)

	redisDel(key, c)

	value, err = redisGetString(key, c)

	if err != nil {
		log.Fatalf("2回目 %s", err.Error())
	}
}
```