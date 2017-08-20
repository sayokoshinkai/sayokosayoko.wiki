public class God {

	public static void main(String[] args) {
		//変数宣言
		int[] onetou = new int[10];
		int[] twotou = new int[10];
		int[] threetou = new int[3];
		int total = 0;

		int[] flame = new int[10];

		//フレームカウント用
		int i = 1;
		int j = 1;

		//キーボード準備
		Scanner scan = new Scanner (System.in);
		String str;



		//9フレームまで入力(フレームは10こ用意)
		for (i = 0; i < 10; i++  ){

			if (i != 9){

				//通常のフレームスタート　１投目
				while (true) {

					//点数入力
					System.out.print("1投目を投げてください→");
					str = scan.nextLine();

					//空文字の場合、エラーメッセージを出す
					if(str.equals(" ")){
						System.out.println("何も入力されていません。再度、数字を入力してください。");
						continue;
					}
				}

				//string型からint型へ変換
				onetou[i] = Integer.parseInt(str);

				//範囲外の数字が入力。再度正しい数字を入力するよう促す
				if(onetou[1] > 10){
					System.out.println("→範囲外の数字が入力されました。再度、数字を入力してください。");

				}

				//2投目
				while (true) {

					//点数入力
					System.out.print("2投目を投げてください→");
					str = scan.nextLine();

					//空文字の場合、エラーメッセージを出す
					if(str.equals(" ")){
						System.out.println("何も入力されていません。再度、数字を入力してください。");
						continue;
					}
				}
				//文字列が入力された場合の例外処理
				//string型からint型へ変換
				twotou[i] = Integer.parseInt(str);

				//範囲外の数字が入力。再度正しい数字を入力するよう促す
				if(threetou[2] > 10){
					System.out.println("→範囲外の数字が入力されました。数字を入力してください。");
					continue;
				}

				if (threetou[1] != 10 && threetou[1]+ threetou[2] >= 11 ){
					System.out.println("10をこえてます。やりなおし。");
				}

			}



			if (i == 9){
				while (true) {

					//点数入力
					System.out.print("1投目を投げてください→");
					str = scan.nextLine();

					//空文字の場合、エラーメッセージを出す
					if(str.equals(" ")){
						System.out.println("何も入力されていません。再度、数字を入力してください。");
						continue;
					}

					//文字列が入力された場合の例外処理
					//string型からint型へ変換
					threetou[0] = Integer.parseInt(str);

					//範囲外の数字が入力。再度正しい数字を入力するよう促す
					if(threetou[0] > 10){
						System.out.println("→範囲外の数字が入力されました。再度、数字を入力してください。");
						continue;
					}

					//2投目
					System.out.println("2投目");
					str = scan.nextLine();

					//空文字の場合、エラーメッセージを出す
					if(str.equals(" ")){
						System.out.println("何も入力されていません。再度、数字を入力してください。");
						continue;
					}

					//string型からint型へ変換
					threetou[1] = Integer.parseInt(str);

					//範囲外の数字が入力。再度正しい数字を入力するよう促す
					if(threetou[1] > 10){
						System.out.println("→範囲外の数字が入力されました。数字を入力してください。");
						continue;
					}

					if (threetou[i] != 10 && threetou[i]+ threetou[i] >= 11 ){
						System.out.println("10をこえてます。やりなおし。");
					}
				}
			}

			if (i == 9 ||threetou[1] == 10 || threetou[2] == 10 || threetou[1] + threetou[2] == 10){

				while(true){
					System.out.print("3投目を投げてください→");
					str = scan.nextLine();

					//空文字の場合、エラーメッセージを出す
					if(str.equals(" ")){
						System.out.println("何も入力されていません。再度、数字を入力してください。");
						continue;
					}
					//文字列が入力された場合の例外処理
					try{
						//string型からint型へ変換
						threetou[2] = Integer.parseInt(str);

						//範囲外の数字が入力。再度正しい数字を入力するよう促す
						if(threetou[2] > 10){
							System.out.println("→範囲外の数字が入力されました。数字を入力してください。");
							continue;
						}

						if (threetou[0] != 10 && threetou[0]+ threetou[1] >= 11 ){
							System.out.println("10をこえてます。やりなおし。");
						}

					} catch(NumberFormatException e){
						System.out.println("文字列が入力されました。再度、0から100までの数字を入力してください。");
						continue;
					}

				}

			}

			//１フレームごと計算(9フレームまで)
			for(j = 0;  j < 8 ; j++){

				//iは得点配列のインデント
				i = 0;
				i++;

				//1投目と2投目を足す
				flame[j] = onetou[i] + twotou[i];

				//ストライクの場合
				if(onetou[i] == 10 || twotou[i] == 10){

					if (i == 8 ){
						flame[j] = 10 + threetou[1] +threetou[2];
					}else if ( i == 7){
						flame[j] = 10 + threetou[1];
					}else{
						flame[j] = 10 + onetou[i + 1] +twotou[i + 1];
					}

					//ダブルの時
					if(onetou[i + 1] == 10){
						if (i == 8 ){
							flame[j] = 20;
						}else if(i == 7){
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
							flame[j] = 10 + threetou[0];
						}else{
							flame[j] = 10 +onetou[i + 1];
						}
					}

				}

				//特例の10フレーム計算
				flame[10] = threetou[0] + threetou[1] + threetou[3];

				//合計計算
				for (i = 0 ; i < 10 ; i++){
					total += flame[i];
				}

				System.out.println("合計は" + total + "点です");

			}
		}
	}
}
