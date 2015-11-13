We should refresh materalized top_reviews: REFRESH MATERIALIZED VIEW top_reviews;

 DROP MATERIALIZED VIEW top_reviews;
 CREATE MATERIALIZED VIEW top_reviews AS  CREATE MATERIALIZED VIEW top_reviews AS SELECT *
FROM ( SELECT DISTINCT ON (r.username) r.*
  FROM(SELECT 
 users.username,
 users.id AS user_id, 
 users.hash_url_image,
reviews.body, 
 reviews.stars, 
 reviews.repurchase::varchar, 
         reviews.created_at, 
         reviews.id, 
 most_famous_products.number_reviews,
 max_votes_per_product.numvotes AS votes,
     products.product_name, 
         products.brand_name, 
         products.id             AS product_id, 
         products.hash_url_image AS hash_image_product 
 FROM 
 (SELECT distinct on (reviews.product_id) rv.*
from (select r.product_id, r.id, count(*) as numvotes
      from reviews r join
           votes v
           on r.id = v.review_id
      group by r.product_id, r.id
     ) rv,reviews
WHERE rv.id = reviews.id
order by reviews.product_id, numvotes desc
) AS max_votes_per_product, 
 (SELECT   count(*) AS number_reviews, 
                           product_id 
                  FROM     reviews, votes
                  WHERE reviews.id = votes.review_id
                  GROUP BY product_id 
                  ORDER BY number_reviews ) most_famous_products, 
reviews,
products,
users         
 WHERE max_votes_per_product.product_id = most_famous_products.product_id AND max_votes_per_product.id = reviews.id AND reviews.product_id = products.id AND users.id = reviews.user_id) r
 ORDER BY r.username, r.votes DESC) r2
 ORDER BY votes DESC
 LIMIT 4;