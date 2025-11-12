## Question 1

MATCH (u:User) 
RETURN u.id, u.username, u.name 
ORDER BY rand() LIMIT 5;

## Question 2

MATCH (u:User) 
RETURN u.id, u.username, u.name 
ORDER BY rand() LIMIT 5;

## Question 3

MATCH (t:Tweet) 
RETURN t.id, t.text 
ORDER BY rand() LIMIT 3;

## Question 4

MATCH (r:Tweet)-[e:RETWEETS]->(o:Tweet)
RETURN r, e, o
LIMIT 25;

## Question 5

MERGE évite les doublons en réutilisant un nœud/relation existant si la clé (ex. id) existe déjà. CREATE insère à chaque fois un nouvel élément → risque de doublons.

## Question 6

MATCH (t:Tweet)
WITH count(t) AS total,
     sum(CASE WHEN t.createdAt IS NULL THEN 1 ELSE 0 END) AS missing
RETURN missing AS missingCount,
       total,
       round(100.0 * missing / total, 2) AS missingPct,
       (total - missing) AS presentCount;

## Question 7

MATCH ()-[r]->()
RETURN type(r) AS relType, count(*) AS n
ORDER BY n DESC;

## Question 8 

MATCH (rt:Tweet)-[:RETWEETS]->(orig:Tweet)
RETURN rt.id AS retweetId, rt.text AS retweetText,
       orig.id AS origId,   orig.text AS origText
LIMIT 5;

## Question 9

MATCH (t:Tweet)
WITH date(t.createdAt).year AS year, count(*) AS n
RETURN year, n
ORDER BY year;

## Question 10

MATCH (t:Tweet)
WHERE t.createdAt >= datetime('2021-01-01') 
  AND t.createdAt <  datetime('2022-01-01')
RETURN count(t) AS tweets_2021;

## Question 11

MATCH (t:Tweet)
WITH date(t.createdAt) AS d, count(*) AS n
RETURN d, n
ORDER BY n DESC
LIMIT 4;

## Question 12

MATCH (u:User)<-[:MENTIONS]-(:Tweet)
WHERE NOT (u)-[:PUBLISH]->(:Tweet)
RETURN count(DISTINCT u) AS nbUsers,
       collect(DISTINCT u.username)[0..15] AS sample;

## Question 13

MATCH (rt:Tweet)-[:RETWEETS]->(orig:Tweet)<-[:PUBLISH]-(u:User)
RETURN u.username, count(DISTINCT rt) AS distinctRetweets
ORDER BY distinctRetweets DESC
LIMIT 5;

## Question 14

MATCH (:Tweet)-[:MENTIONS]->(u:User)
RETURN u.username, count(*) AS mentions
ORDER BY mentions DESC
LIMIT 5;

## Question 15

MATCH (u:User)<-[:FOLLOWS]-(:User)
RETURN u.username, count(*) AS followers
ORDER BY followers DESC
LIMIT 10;

## Question 16

MATCH (u:User)-[:FOLLOWS]->(:User)
RETURN u.username, count(*) AS following
ORDER BY following DESC
LIMIT 10;