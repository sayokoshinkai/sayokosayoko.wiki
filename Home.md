import java.util.InputMismatchException;
import java.util.Scanner;
public class God {

	public static void main(String[] args) {
		//変数宣言
		int[] onetou = new int[11];
		int[] twotou = new int[11];
		int[] threetou = new int[11];
		int total = 0;

		int[] flame = new int[11];

		int i = 1;
		int j = 1;

		//キーボード準備
		Scanner scan = new Scanner (System.in);



		//9フレームまで入力(フレームは10こ用意)
		label: for (i = 1; i < 11; i++  ){

			System.out.println(i + " フレームスタート");

			//特例の10フレーム
			if (i == 10){
				onetou[10] = 0;
				twotou[10] = 0;
				//1投目
				System.out.print("1投目を投げてください→");
				threetou[1] = scan.nextInt();
				if (threetou[1] > 10 ){
					System.out.println("範囲外です。初めからやりなおし");
					break label;
				}


				//2投目

				System.out.print("2投目を投げてください→");
				threetou[2] = scan.nextInt();
				if (threetou[2] > 10 ){
					System.out.println("範囲外です。初めからやりなおし");
					break label;
				}else if (threetou[1] != 10 && threetou[1]+ threetou[2] >= 11 ){
					System.out.println("10をこえてます。初めからやりなおし。");
					break label;
				}

				//ストライク・スペアの場合の3投目
				if(threetou[1] == 10 || threetou[2] == 10 || threetou[1] + threetou[2] == 10){
					System.out.print("3投目を投げてください→");
					threetou[3] = scan.nextInt();
					//範囲外
					if (threetou[3] > 10 ){
						System.out.println("範囲外です。初めからやりなおし");
						break label;
					}
				} else {
					//3投目
					threetou[3] = 0;
				}
				break;
			}


			//１投目
			System.out.print("1投目を投げてください→");
			onetou[i] = scan.nextInt();

			//範囲外
			if (onetou[i] > 10 ){
				System.out.println("範囲外です。初めからやりなおし");
				break label;
			}

			//ストライクの時
			if (onetou[i] ==10){
				System.out.println("ストライク");
				twotou[i] = 0;
				//ストライクでない時
			} else {
				System.out.print("2投目を投げてください→");
				twotou[i] = scan.nextInt();

				if (twotou[i] > 10 ){
					System.out.println("範囲外です。初めからやりなおし");
					break label;
				}

				if (onetou[i] + twotou[i] >= 11 ){
					System.out.println("10をこえてます。初めからやりなおし。");
					break label;
				}
			}
		}

		//１フレームごと計算(9フレームまで)
		for(j = 1;  j < 10 ; j++){

			//iは得点配列のインデント
			i = 1;
			i++;

			//1投目と2投目を足す
			flame[j] = onetou[i] + twotou[i];

			//ストライクの場合
			if(onetou[i] == 10 || twotou[i] == 10){

				if (i == 9 ){
					flame[j] = 10 + threetou[1] +threetou[2];
				}else if ( i == 8){
					flame[j] = 10 + threetou[1];
			}else{
					flame[j] = 10 + onetou[i + 1] +twotou[i + 1];
				}

				//ダブルの時
				if(onetou[i + 1] == 10){
					if (i == 9 ){
						flame[j] = 20;
					}else if(i == 8){
						flame[j] = 10 + 10 + threetou[1];
					}else{
						flame[j] = 10 + 10 +onetou[i + 2];
					}

					//ターキーの時
					if(onetou[i + 2] == 10){
						flame[j] = 30;
					}
					//スペアの場合
				}else if (onetou[i] + twotou[i] == 10){
					if (i == 9){
						flame[j] = 10 + threetou[1];
					}
					flame[j] = 10 +onetou[i + 1];
				}
			}
			//特例の10フレーム
			flame[10] = onetou[10] + twotou[10] + threetou[10];
		}


		//合計計算
		for (i = 1 ; i < 11 ; i++){
			total += flame[i];
		}


		System.out.println("合計は" + total + "点です");

	}
}
