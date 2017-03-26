Welcome to the api wiki!
## data points
 * group by type based on Vcpu and ram 
 * price history for set of servers total be hour day week and month
 * multi set prediction for year month based on transitioning set 
 * track ttl for launched instance to response and store by customer group

## workflow
 * hourly data collection per region sort by AZ and family with price
 * sub request for best price for group X in region Y
 * predict next hours going rate add 10-30% based on expected changes
 * if forcasted rate cheaper by X percent X=aggression level launch server 
 * after server is healthy in ELB and TTL passes terminate old server/most expensive server next hour
 * continue tell as many servers as possible reach Y (y = balance) 
 * predict possible terminations due to schedule or cost increase
 * if expected increase then prepare next bid


