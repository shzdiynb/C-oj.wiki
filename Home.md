Welcome to the C-oj wiki!
#include<stdio.h>
int main()
{
	int n,m,i;
	while(1)
	{
		scanf("%d",&n);
		int sum=0;
		if(n==0)
		break;
		for(i=0;i<n;i++)
		{
			scanf("%d",&m);
			sum=sum+m;
		}
		printf("%d\n",sum);
		sum=0;
	}
	return 0;
 } **_************_**